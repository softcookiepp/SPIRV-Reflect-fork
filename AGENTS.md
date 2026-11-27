# SPIRV-Reflect — Developer Guide

A lightweight C/C++ library for reflecting on compiled SPIR-V shader bytecode, primarily targeting Vulkan applications. It parses SPIR-V instructions to deduce descriptor bindings, push-constant layout, uniform-buffer struct layout, interface (input/output) variables, specialization constants, entry-point resource usage, and more.

---

## 1. Project Structure

```
spirv_reflect.h          # C++-only header — enums, structs, C API, C++ wrapper
spirv_reflect.c          # C implementation (~6200 lines)
main.cpp                 # CLI tool driver (spirv-reflect executable)
CMakeLists.txt           # Build configuration (CMake ≥ 3.16)
examples/                # Sample programs demonstrating API usage
tests/                   # googletest suite + test shaders
  glsl/                  # GLSL → SPIR-V test cases
  hlsl/                   # HLSL → SPIR-V test cases
  interface/             # Interface variable tests
  push_constants/        # Push constant layout tests
  raytrace/               # Ray-tracing descriptor tests
  mesh_shader_ext/       # Mesh-shader extension tests
  ...
third_party/googletest/  # googletest submodule
include/spirv/unified1/  # Vendored spirv.h
common/                  # Shared CLI helpers (output_stream)
```

The entire reflection engine lives in `spirv_reflect.c` + `spirv_reflect.h`. The header is **C++-only**: it pulls in `<cstdint>`, `<cstring>`, and the C++ wrapper (`spv_reflect::ShaderModule`). `spirv_reflect.c` is compiled separately (as C) and included by the header in non-header-only TUs.

---

## 2. Build System (CMake)

| Option | Default | Description |
|---|---|---|
| `SPIRV_REFLECT_EXECUTABLE` | ON | Build `spirv-reflect` CLI tool |
| `SPIRV_REFLECT_STATIC_LIB` | OFF | Build static library target `spirv-reflect-static` |
| `SPIRV_REFLECT_SHARED_LIB` | OFF | Build shared library target `spirv-reflect-shared` |
| `SPIRV_REFLECT_BUILD_TESTS` | OFF | Build googletest-based test suite |
| `SPIRV_REFLECT_ENABLE_ASSERTS` | OFF | Enable internal `assert()` checks |
| `SPIRV_REFLECT_ENABLE_ASAN` | OFF | Address sanitizer |
| `SPIRV_REFLECT_EXAMPLES` | ON | Build example programs |
| `SPIRV_REFLECT_INSTALL` | ON | Install targets |

**Typical commands:**

```bash
# Build CLI + examples
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Build tests
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DSPIRV_REFLECT_BUILD_TESTS=ON
cmake --build build
cd build && ctest --output-on-failure

# Static library
cmake -B build -DSPIRV_REFLECT_STATIC_LIB=ON
cmake --build build
```

The C++ standard is C++14 for the library, C++11 for consumers.

### Vulkan SDK requirement

Only `spirv.h` is needed. By default the vendored copy in `include/spirv/unified1/` is used. To use a system-installed one:

```cmake
target_compile_definitions(my_target PUBLIC SPIRV_REFLECT_USE_SYSTEM_SPIRV_H)
```

## Architecture: C++-only header

`spirv_reflect.h` is now C++-only. It uses `<cstdint>` and `<cstring>`, and always includes the `spv_reflect::ShaderModule` C++ wrapper (disable with `#define SPIRV_REFLECT_DISABLE_CPP_BINDINGS` before including). The C API functions (`spvReflect*`) are declared with `extern "C"` linkage for C++ callers.

`spirv_reflect.c` is compiled as C. It defines `SPIRV_REFLECT_DISABLE_CPP_BINDINGS` before including the header to prevent the C++ wrapper from being compiled in C. The header includes `spirv_reflect.c` at the bottom (wrapped in `extern "C"` for C++ TUs), unless `SPIRV_REFLECT_HEADER_ONLY` is defined.

```
spirv_reflect.h
├── C enums & structs (C-compatible POD)
├── C API declarations (extern "C")
├── spv_reflect::ShaderModule C++ wrapper
└── #include "spirv_reflect.c"  [if !SPIRV_REFLECT_HEADER_ONLY]
```

C callers include only `spirv_reflect.h` (gets structs + C API declarations). C++ callers get the wrapper too. The C implementation is compiled in exactly one TU per target via `SPIRV_REFLECT_HEADER_ONLY`.

---

## 3. Core API

### 3.1 Lifecycle

```c
SpvReflectShaderModule module = {};
SpvReflectResult result = spvReflectCreateShaderModule(size, spirv_data, &module);
// ... query ...
spvReflectDestroyShaderModule(&module);
```

`spvReflectCreateShaderModule2()` accepts an additional `SpvReflectModuleFlags` parameter.
Use `SPV_REFLECT_MODULE_FLAG_NO_COPY` to avoid the library making an internal copy of the SPIR-V bytecode (caller must keep the memory alive).

### 3.2 The two-phase enumerate pattern

Almost every query follows this idiom:

```c
// Phase 1 — get count
uint32_t count = 0;
spvReflectEnumerateDescriptorBindings(&module, &count, NULL);

// Phase 2 — populate
SpvReflectDescriptorBinding** bindings = malloc(count * sizeof(*bindings));
spvReflectEnumerateDescriptorBindings(&module, &count, bindings);
// count is unchanged; bindings array is now populated
// (caller must NOT free individual binding pointers)
```

### 3.3 Entry-point-scoped queries

When a module has multiple entry points, the `*EntryPoint*` variants walk the static call tree:

| Function | Purpose |
|---|---|
| `spvReflectEnumerateEntryPointDescriptorBindings` | Bindings used by a specific entry point |
| `spvReflectEnumerateEntryPointDescriptorSets` | Descriptor sets used by a specific entry point |
| `spvReflectEnumerateEntryPointInputVariables` | Input variables of a specific entry point |
| `spvReflectEnumerateEntryPointOutputVariables` | Output variables of a specific entry point |
| `spvReflectEnumerateEntryPointPushConstantBlocks` | Push constants of a specific entry point |
| `spvReflectEnumerateEntryPointInterfaceVariables` | All interface vars of a specific entry point |

Direct-lookup equivalents (`spvReflectGetDescriptorBinding`, `spvReflectGetEntryPointDescriptorBinding`, etc.) provide O(1) lookup by binding/set or location/semantic.

### 3.4 Runtime remapping

SPIRV-Reflect can modify both the reflection data **and** the underlying SPIR-V bytecode:

| Function | What it changes |
|---|---|
| `spvReflectChangeDescriptorBindingNumbers` | Binding number + set of a specific binding |
| `spvReflectChangeDescriptorSetNumber` | Set number for every binding in a set |
| `spvReflectChangeInputVariableLocation` | Location of an input variable |
| `spvReflectChangeOutputVariableLocation` | Location of an output variable |

After remapping, retrieve the modified SPIR-V code with `spvReflectGetCode()`. Changes propagate to all entry points that reference the affected element. Use `SPV_REFLECT_BINDING_NUMBER_DONT_CHANGE` / `SPV_REFLECT_SET_NUMBER_DONT_CHANGE` sentinel constants to leave a value unchanged.

### 3.5 C++ wrapper

`#include "spirv_reflect.h"` inside `extern "C"` provides the `spv_reflect::ShaderModule` class:

```cpp
#include "spirv_reflect.h"  // after C API section

using namespace spv_reflect;

ShaderModule module(spirv_size, spirv_data);
if (module.GetResult() != SPV_REFLECT_RESULT_SUCCESS) { /* handle */ }

// Move semantics supported
ShaderModule other = std::move(module);

// Methods mirror the C API (e.g. EnumerateDescriptorBindings, GetDescriptorBinding)
```

Disable with `#define SPIRV_REFLECT_DISABLE_CPP_BINDINGS` before including the header.

---

## 4. Key Data Structures

| Struct | Meaning |
|---|---|
| `SpvReflectShaderModule` | Top-level container returned by `CreateShaderModule` |
| `SpvReflectDescriptorBinding` | Single descriptor binding (set, binding, type, array info, image traits, block member) |
| `SpvReflectDescriptorSet` | Grouping of bindings under a set number |
| `SpvReflectEntryPoint` | Parsed entry point with its local resources, execution mode, local-size, etc. |
| `SpvReflectBlockVariable` | Push constant or UBO member block (offset, size, padded_size, nested members) |
| `SpvReflectInterfaceVariable` | Input/output variable (location, semantic, built-in, format, type description) |
| `SpvReflectSpecializationConstant` | Specialization constant (SPIR-V ID, constant ID, default value) |
| `SpvReflectTypeDescription` | OpType* instruction metadata (numeric/image/array traits, storage class) |

### Type flags

`SpvReflectTypeFlags` uses bit-OR combinations of `SPV_REFLECT_TYPE_FLAG_*` values (e.g., `SPV_REFLECT_TYPE_FLAG_STRUCT | SPV_REFLECT_TYPE_FLAG_ARRAY`). The `traits` union provides detailed numeric, image, or array layout.

### Decoration flags

`SpvReflectDecorationFlags` includes `SPV_REFLECT_DECORATION_BLOCK`, `BUFFER_BLOCK`, `ROW_MAJOR`, `COLUMN_MAJOR`, `BUILT_IN`, `NON_READABLE`, `NON_WRITABLE`, etc. HLSL row/column-major decorations are read as-is (not corrected).

---

## 5. CLI Tool (`spirv-reflect`)

```bash
./build/bin/spirv-reflect [OPTIONS] shader.spv
```

| Flag | Description |
|---|---|
| `--help, -h` | Print usage |
| `-o FILE, --output FILE` | Write to file instead of stdout |
| `-y, --yaml` | YAML output format |
| `-v N, --verbosity N` | YAML verbosity: 0 = bindings only, 1 = + type descriptions, 2 = + full SPIR-V bytecode |
| `-e, --entrypoint` | List entry points |
| `-s, --stage` | List Vulkan shader stages |
| `-f, --file` | Print source file embedded in SPIR-V |
| `-fcb, --flatten-cbuffers` | Flatten constant buffers on non-YAML output |

Can also read SPIR-V from stdin if no file argument is provided.

Single executable target: `spirv-reflect`.

---

## 6. Testing

```bash
git submodule init && git submodule update
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DSPIRV_REFLECT_BUILD_TESTS=ON
cmake --build build
cd build && ctest --output-on-failure
```

Tests live in `tests/test-spirv-reflect.cpp` and use googletest parameterized tests. Test shaders (`.spv`, `.glsl`, `.hlsl`) and golden YAML files are in subdirectories under `tests/`. The `tests/build_all_shaders.py` script regenerates `.spv` files from source shaders. The `tests/build_golden_yaml.py` script regenerates golden YAML outputs.

The test suite verifies:
- Enum alignment with `VkFormat`, `VkDescriptorType`, `VkShaderStageFlagBits`
- Input/output variable extraction
- Descriptor binding extraction
- Push constant block layout
- HLSL resource type mapping
- Built-in variable detection
- Ray-tracing descriptor types
- Mesh shader extensions
- Specialization constants
- Multi-entry-point handling
- Graph entry points (`SPV_ARM_graph`)
- Variable access tracking

---

## 7. Integration Patterns

### 7.1 Minimal header-only integration

Copy `spirv_reflect.h` and `spirv_reflect.c` into your project and compile the C file. Include the header wherever you need reflection.

### 7.2 Generating Vulkan descriptor set layouts

```c
// See examples/main_descriptors.cpp for full example
uint32_t set_count = 0;
spvReflectEnumerateDescriptorSets(&module, &set_count, NULL);

// For each set, iterate bindings and build VkDescriptorSetLayoutBinding[]
```

### 7.3 Generating push-constant structures

```c
uint32_t pc_count = 0;
spvReflectEnumeratePushConstantBlocks(&module, &pc_count, NULL);

// Each SpvReflectBlockVariable contains offset, size, padded_size
// and a linked list of members with their own offsets and sizes
```

### 7.4 Generating VkPipelineVertexInputStateCreateInfo

```c
// See examples/main_io_variables.cpp for full example
// Enumerate input variables and map SpvReflectFormat → VkFormat
// Build VkVertexInputAttributeDescription[] from location, format, offset
```

---

## 8. Coding Conventions

- **File naming:** `.h` / `.c` for implementation, `.cpp` for C++ wrappers and CLI
- **Header:** `spirv_reflect.h` is C++-only (`<cstdint>`, `<cstring>`, C++ wrapper). `#include "spirv_reflect.c"` at the bottom unless `SPIRV_REFLECT_HEADER_ONLY` is defined.
- `spirv_reflect.c` defines `SPIRV_REFLECT_DISABLE_CPP_BINDINGS` before including the header to skip the C++ wrapper in C builds.
- **Naming:** `spvReflect*` prefix for public API, `SpvReflect*` for types
- **Style:** clang-format compatible; the CLI target compiles with `-Wall -Wextra -Wpedantic -Werror`
- **Windows:** `_CRT_SECURE_NO_WARNINGS` suppresses MSVC C4996 on standard C functions
- **Assertions:** `SPIRV_REFLECT_ENABLE_ASSERTS` defines internal `SPV_REFLECT_ASSERT` macros
- **Error handling:** All functions return `SpvReflectResult`; `SPV_REFLECT_RESULT_SUCCESS` indicates success

### Result codes

| Code | Meaning |
|---|---|
| `SPV_REFLECT_RESULT_SUCCESS` | Operation succeeded |
| `SPV_REFLECT_RESULT_NOT_READY` | Module not yet created |
| `SPV_REFLECT_RESULT_ERROR_PARSE_FAILED` | SPIR-V parse error |
| `SPV_REFLECT_RESULT_ERROR_ALLOC_FAILED` | Memory allocation failure |
| `SPV_REFLECT_RESULT_ERROR_RANGE_EXCEEDED` | Index out of bounds |
| `SPV_REFLECT_RESULT_ERROR_NULL_POINTER` | NULL argument |
| `SPV_REFLECT_RESULT_ERROR_INTERNAL_ERROR` | Internal assertion / inconsistency |
| `SPV_REFLECT_RESULT_ERROR_COUNT_MISMATCH` | Count doesn't match expected |
| `SPV_REFLECT_RESULT_ERROR_ELEMENT_NOT_FOUND` | No element matches query |
| `SPV_REFLECT_RESULT_ERROR_SPIRV_*` | Various SPIR-V parse errors |

---

## 9. Supported SPIR-V Features

- All core Vulkan shader stages (Vertex, Tessellation, Geometry, Fragment, Compute)
- NV/EXT mesh shaders (`SPV_REFLECT_SHADER_STAGE_MESH_BIT_*`)
- NV/EXT task shaders
- Ray-tracing (all pipeline stages)
- `SPV_EXT_descriptor_heap` — resource heap access patterns
- `SPV_ARM_graph` — graph entry points
- `SPV_GOOGLE_user_type` — HLSL resource type classification
- `SPV_ARM_tensor` — tensor types
- Specialization constants (including `OpSpecConstantOp`)
- Physical Storage Buffer pointers
- 16-bit types
- Built-in variables (all `SpvBuiltIn` values)
- HLSL semantics (SV_*, TEXCOORD*, etc.)

---

## 10. Known Limitations

- **Not a validator** — assumes valid SPIR-V input. Run `spirv-val` first.
- Row/column-major decorations are read as-is from SPIR-V (not corrected to HLSL semantics).
- The module-level fields on `SpvReflectShaderModule` reflect the **first** entry point; use per-entry-point queries for multi-entry-point modules.
- `SPV_REFLECT_MAX_DESCRIPTOR_SETS` (64) and `SPV_REFLECT_MAX_ARRAY_DIMS` (32) are compile-time limits.
- Type descriptions are shared between variables with identical underlying types.

---

## 11. File Layout Reference

| File | Lines | Purpose |
|---|---|---|
| `spirv_reflect.h` | ~2540 | C++-only header — enums, structs, C API declarations, C++ wrapper, C impl include |
| `spirv_reflect.c` | ~6162 | Full reflection implementation (compiled as C) |
| `main.cpp` | ~215 | CLI tool |
| `common/output_stream.h` | — | YAML/text output helpers |
| `examples/main_descriptors.cpp` | — | Descriptor layout generation demo |
| `examples/main_io_variables.cpp` | — | Vertex input state demo |
| `examples/main_explorer.cpp` | — | Interactive debugger-friendly explorer |
| `tests/test-spirv-reflect.cpp` | ~1350 | googletest suite |

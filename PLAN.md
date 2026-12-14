# easy-gl Improvement Plan

This document lists concrete tasks to improve easy-gl's correctness, completeness,
and usability.  Tasks are grouped by theme and ordered roughly by priority within
each group.

**Current phase:** Feature completion — all planned API tasks from PLAN.md have been implemented.
- Remaining work is configuration extensions (S1/S2), build hygiene (W1-W3), tests (U1/U2), and examples (V1-V3).

## Next smallest tasks

1. **S1 — Add `log_callback` to `Config`**
    - Files: `include/easygl/Config.hpp`
    - Add `std::function<void(std::string_view)> log_callback;` field.
    - Verify: `cmake --build build` passes cleanly.

2. **S2 — Add `auto_error_check` to `Config` + wire it in `Device`**
    - Files: `include/easygl/Config.hpp`, `src/Device.cpp`
    - When `auto_error_check = true`, call `glGetError()` after operations in debug builds and invoke `log_callback`.
    - Verify: build passes; optionally add a test.

3. **W1 — Fix CMake C++ standard**
    - File: `CMakeLists.txt`
    - Change `CXX_STANDARD 23` to `CXX_STANDARD 20`; add `CXX_STANDARD_REQUIRED ON`.
    - Verify: `cmake --build build` passes.

4. **W2 — Verify `EASYGL_BUILD_TESTS` option works cleanly**
    - File: `CMakeLists.txt`, `tests/CMakeLists.txt`
    - Ensure `cmake -B build -DEASYGL_BUILD_TESTS=OFF` builds without the test targets.
    - Verify: `cmake --build build -DEASYGL_BUILD_TESTS=OFF` produces no test binaries.

5. **W3 — Add `cmake/EasyGlInstall.cmake` package export**
    - Files: `CMakeLists.txt`, new `cmake/EasyGlInstall.cmake`
    - Add `configure_package_config_file` + `write_basic_package_version_file`.
    - Verify: `cmake --install build --prefix /tmp/easy-gl-install` and check for `easy-glConfig.cmake`.

6. **U1 — Add one real headless test using EGL pbuffer**
    - Files: new `tests/headless/HeadlessContext.hpp`, `tests/headless/BufferTest.cpp`
    - Create EGL pbuffer context; test `Buffer::create_vertex_buffer` + `is_valid_gl_object()`.
    - Verify: `./build/tests/easy-gl-headless-tests` passes.

7. **V1 — Add textured-quad example**
    - Files: new `examples/hello-textured-quad/`
    - Demonstrate `Texture::create_2d_rgba8`, `Sampler::create_linear_clamp`, `ScopedBind`.
    - Verify: example builds and links.

8. **V3 — Add UBO example**
    - Files: new `examples/hello-ubo/`
    - Demonstrate `Buffer` with `UniformBuffer`, `Program::uniform_block_index`, `set_uniform_block_binding`.
    - Verify: example builds and links.

## Group A — API correctness: remove raw handles from the public interface

### A6 — Fix undocumented side-effects in `Texture::set_image_2d` convenience overload

The overload `set_image_2d(target, level, width, height, data)` silently:
- binds the texture
- sets pixel unpack alignment to 1
- sets MinFilter, MagFilter, WrapS, WrapT

Document these side-effects clearly in the header, or split into an explicit
`upload_rgba8` named factory that lists what it does.

---

## Group B — New `std::span`-based typed upload helpers

### B3 — `Texture::set_image_2d` span overload

```cpp
template<typename T>
void set_image_2d(TextureTarget, int level,
                  InternalFormat, int width, int height,
                  PixelFormat, PixelType, std::span<const T> data);
```
Ensures the span size is consistent with `width * height` in debug builds.

---

## Group D — RAII binding guards

### D1 — `ScopedBind<T>` helper

A generic scoped binder that binds on construction and restores/unbinds on
destruction:

```cpp
// include/easygl/detail/ScopedBind.hpp
template<typename Resource>
class ScopedBind
{
public:
    explicit ScopedBind(const Resource& r, /* bind args */);
    ~ScopedBind();
    ScopedBind(const ScopedBind&) = delete;
    ScopedBind& operator=(const ScopedBind&) = delete;
};
```

Provide specialisations for at least `Texture`, `Buffer`, `VertexArray`,
`Framebuffer`, `Renderbuffer`, `Sampler`.

---

## Group F — State query methods (`glGet*`)

### F10 — `Query` parameter getter

```cpp
[[nodiscard]] unsigned int result_u64() const;   // 64-bit timer query result
```

---

## Group G — GL object existence checks (`glIs*`)

### G1 — `is_valid_gl_object()` on each resource class

Add a method that calls the GL validator (not just checking `handle_ != 0`):

```cpp
// Buffer
[[nodiscard]] bool is_valid_gl_object() const;  // calls glIsBuffer
// Texture      → glIsTexture
// Program      → glIsProgram
// Shader       → glIsShader
// VertexArray  → glIsVertexArray
// Framebuffer  → glIsFramebuffer
// Renderbuffer → glIsRenderbuffer
// Sampler      → glIsSampler
// Query        → glIsQuery
// Sync         → glIsSync
// TransformFeedback → glIsTransformFeedback
// ProgramPipeline   → glIsProgramPipeline
```

---


## Group M — Debug message API

### M1 — `Device` debug callback and message control

```cpp
using DebugCallback = void(*)(DebugSource, DebugType, unsigned int id,
                               DebugSeverity, std::string_view message);
void set_debug_callback(DebugCallback callback, void* user_param = nullptr);
void set_debug_message_control(DebugSource, DebugType, DebugSeverity,
                                std::span<const unsigned int> ids, bool enabled);
void insert_debug_message(DebugSource, DebugType, unsigned int id,
                           DebugSeverity, std::string_view message);
[[nodiscard]] std::string get_object_label(DebugObjectLabel, unsigned int name) const;
```

---

## Group R — `Sync` portability fix

## Group S — `Config` extensions

### S1 — Add configurable debug-log sink to `Config`

```cpp
struct EASYGL_API Config
{
    bool throw_on_missing_feature = true;
    bool enable_debug_logging     = false;
    bool validate_calls           = true;
    // NEW:
    std::function<void(std::string_view)> log_callback;
};
```
Without this, `enable_debug_logging` has nowhere to send its output.

---

### S2 — Add `auto_error_check` flag to `Config`

When `true`, `Device` calls `glGetError()` after every operation (debug builds
only) and invokes `log_callback` on non-`NoError` results.

---

## Group U — Testing

### U1 — Set up a headless test suite

Add a `tests/` directory with a CMake target `easy-gl-tests`.  Use a software
rasterizer (Mesa / `llvmpipe`, available in CI) or an EGL pbuffer so tests run
without a display.  Target coverage:

- Buffer: create/destroy, typed upload template, `is_valid_gl_object()`
- Texture: create/destroy, set_image_2d, generate_mipmap
- Program: compile_from_sources, uniform_location, set_uniform round-trip
- VertexArray: create/bind/set_attribute
- Framebuffer: create, attach_texture_2d, is_complete
- Device: initialize, clear, draw_arrays

---

## Group V — Examples

### V1 — Add a textured-quad example

Extend the `examples/` directory with a `hello-textured-quad` that demonstrates
`Texture`, `Sampler`, and `set_image_2d` usage.

---

### V2 — Add an offscreen rendering example

Demonstrate `Framebuffer` + `Renderbuffer` (depth) + `Texture` (color) +
`Device::read_pixels` to render to texture and save a PNG.

---

### V3 — Add a UBO example

Demonstrate `Buffer` with `BufferTarget::UniformBuffer`, `Program::uniform_block_index`,
`set_uniform_block_binding`, and `bind_base`.

---

## Group W — Build / CMake hygiene

### W1 — Align CMakeLists C++ standard setting

`set_target_properties` sets `CXX_STANDARD 23` while CLAUDE.md says the target
baseline is C++20.  Decide the actual minimum, document it, and align
`CXX_STANDARD` and `target_compile_features` to match.

---

### W3 — Add `cmake/EasyGlInstall.cmake` for proper package export

Currently `install()` sets up the target but there is no `easy-glConfig.cmake`
package file.  Add `configure_package_config_file` and `write_basic_package_version_file`
so downstream projects can `find_package(easy-gl)`.

---

## Priority summary

| Priority | Groups | Theme |
|----------|--------|-------|
| High | A, R | API correctness (raw handles, portability) |
| High | B, C | Typed upload helpers, named constructors |
| High | W1, W2 | Build hygiene |
| Medium | D, E | RAII guards, shared base class |
| Medium | F, G | State queries, existence checks |
| Medium | H, I | Missing uniform and draw call variants |
| Medium | U | Testing |
| Low | J, K, L, M, N, O, P | Full meta-gl coverage |
| Low | Q, S, T | Higher-level helpers, config, registry |
| Low | V, W3 | More examples, install export |

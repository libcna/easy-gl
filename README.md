# easy-gl

`easy-gl` is a higher-level OOP/RAII safe C++23 wrapper on top of meta-gl (OpenGL, OpenGLES and WebGL).

It provides a small, modern API for common rendering tasks while keeping platform integration in the host application.

It provides convenient C++ resource classes and ownership/lifetime management while delegating low-level OpenGL calls to meta-gl whenever possible.

## Advantages

- No windowing toolkit lock-in (`SDL`, `GLFW`, `Qt`, etc. stay in host code).
- No context creation in the library (host owns window + GL context lifecycle).
- Public API under `include/easygl` without exposing toolkit types.
- OpenGL/OpenGLES differences are handled through capability checks.
- Owns and release OpenGL resources automatically.
- Hides repetitive low-level binding/deletion details where reasonable.
- Uses meta-gl as the low-level API instead of calling raw OpenGL directly when a meta-gl wrapper exists.

## Project status

This repository currently provides the core needed for initialization, capability detection, and basic draw flow used by:

- `hello-triangle-sdl` - SDL3+OpenGL ES triangle demo (builds, requires display).
- `easy-gl-smoke-tests`
- `easy-gl-resource-smoke-tests`

The API is intentionally compact and evolving.

## To do

**What does NOT work yet:**
- No headless automated test execution against a *real* GL context (no EGL pbuffer setup in CI); all current tests use fake function-pointer loaders instead.
- No real-browser WebGL verification (`WEBGL_lose_context`, actual canvas) — the `emscripten` preset only proves the code cross-compiles and the mock-loader-based logic holds under Node, not that it runs correctly against a real browser GL implementation.
- `Config::log_callback` (S1) is missing, so `enable_debug_logging = true` silently does nothing (no callback hooked up). Fix: implement S1/S2.
- No CMake install/package export (`find_package(easy-gl)` not supported — W3).
- `Query::result_u64()` uses 32-bit `glGetQueryObjectuiv` internally (meta-gl does not expose `glGetQueryObjectui64v`). Returns values ≤ UINT32_MAX only. Suitable for frame counts; not for high-resolution GPU timers.
- `draw_elements_base_vertex` and similar ES 3.2+ functions compile but will fail at runtime on ES 3.0 contexts (expected; no version guard).
- `Program::create_separable` sets `GL_PROGRAM_SEPARABLE` before linking; this is correct for ES 3.1+ but untested at runtime.

## Version

Current release: **0.1.2**, built and tested against meta-gl
[`v0.4.2`](https://github.com/libcna/meta-gl/releases/tag/v0.4.2) .

meta-gl is a sibling checkout (`../meta-gl`), so check out that tag next to easy-gl to reproduce the release.

Compiled code reads the easy-gl version it was built against from `easygl::version_string` and
the `EASYGL_VERSION_*` macros in `<easygl/Version.hpp>`, a header the build generates from
`CMakeLists.txt`.

## Architecture boundaries

`easy-gl` owns OpenGL/OpenGLES interaction and depends on `meta-gl`

The host application owns:

- window creation
- GL context creation and activation
- event processing
- swap/present
- providing a `GetProcAddress` callback

`easy-gl` does **not** create windows or contexts.

## Requirements

- C++23 compiler
- CMake `3.23+`
- A working OpenGL/OpenGLES runtime on target machine
- Host-side context/toolkit integration (example uses `SDL3`)

## Build

```bash
cmake -S . -B build \
  -DEASYGL_BUILD_TESTS=ON \
  -DEASYGL_BUILD_EXAMPLES=ON

cmake --build build --target easy-gl hello-triangle-sdl easy-gl-smoke-tests easy-gl-resource-smoke-tests
```

### CMake options

- `EASYGL_BUILD_SHARED` (default `OFF`) — build shared instead of static library.
- `EASYGL_BUILD_TESTS` (default `ON`) — build test executables.
- `EASYGL_BUILD_EXAMPLES` (default `ON`) — build integration placeholder examples.
- `EASYGL_ENABLE_WARNINGS` (default `ON`) — enable warning profile.
- `EASYGL_USE_SYSTEM_OPENGL` (default `ON`) — link system OpenGL where applicable.

## Run tests

```bash
ctest --test-dir build --output-on-failure
```

## Quick start integration

After your host app creates and activates a GL context, initialize `easy-gl` with a loader callback:

```cpp
#include <easygl/easygl.hpp>

easygl::Device device;
device.initialize(my_get_proc_address); // easygl::GLGetProcAddressFn
```

Toolkit-specific examples are available in:

- `examples/integration-placeholder/README.md`

### Minimal render flow (concept)

```cpp
easygl::Device device;
device.initialize(my_get_proc_address);

easygl::Shader vs(easygl::ShaderStage::Vertex);
vs.compile_from_source(vertex_source);

easygl::Shader fs(easygl::ShaderStage::Fragment);
fs.compile_from_source(fragment_source);

easygl::Program program;
program.attach(vs);
program.attach(fs);
program.link();

easygl::VertexArray vao;
vao.create();

easygl::Buffer vbo;
vbo.create();
vbo.bind(easygl::BufferTarget::Array);
vbo.set_data(vertices, vertices_size);

vao.bind();
vao.set_attribute_pointer(0, 3, easygl::DataType::Float, false, stride, offset);
vao.enable_attribute(0);

device.set_clear_color(0.2f, 0.3f, 0.3f, 1.0f);
device.clear(easygl::ClearFlags::Color);

program.use();
vao.bind();
device.draw_arrays(easygl::PrimitiveType::Triangles, 0, 3);
```

For a complete running sample, see:

- `examples/integration-placeholder/hello-triangle-sdl/HelloTriangle.cpp`

## Public API overview

Main entry points in `include/easygl`:

- `easygl::Device` — initialization, state, draw commands.
- `easygl::Capabilities` / `easygl::ContextInfo` — runtime capability/context inspection.
- `easygl::Shader`, `easygl::Program` — shader compile/link/use.
- `easygl::Buffer`, `easygl::VertexArray`, `easygl::Texture` — GPU resources.
- `easygl::Feature` — explicit feature queries and gating.

## OpenGL vs OpenGLES notes

- Some features are OpenGL-only (for example immediate mode / polygon mode style flags).
- Query support at runtime via `device.supports(...)` or `device.require(...)`.
- Treat unsupported features as unavailable on OpenGLES targets.

## Include

Use the umbrella header:

```cpp
#include <easygl/easygl.hpp>
```

## Tests

**Tests:** Four smoke test binaries exist:
- `easy-gl-smoke-tests` — init/device tests (no GL context required; native/host builds only, see below)
- `easy-gl-resource-smoke-tests` — resource object creation smoke tests (native/host builds only)
- `easy-gl-context-lifecycle-tests` — ResourceRegistry context-loss/restore cycle, plus GLES2/GLES3 tiered mock-loader coverage
- `easy-gl-webgl-tests` — WebGL 1-shaped mock-loader coverage: `ApiKind::WebGL` classification, `GL_OES_vertex_array_object` gating, and `UnsupportedFeatureException` (not a crash) from `Query`/`Sampler`/`TransformFeedback`/`Sync`/`ProgramPipeline`/`Texture::get_level_parameter*` when the underlying entry point is missing

All tests use fake function-pointer loaders and require no real GL context, so they run identically under a native host build (`cmake --preset default`) and cross-compiled with the `emscripten` preset (`cmake --preset emscripten && cmake --build --preset emscripten && ctest --preset emscripten`, executed under Node). `easy-gl-smoke-tests`/`easy-gl-resource-smoke-tests` mock a desktop-OpenGL-shaped context that a real WebGL host can never report (meta-gl always classifies `__EMSCRIPTEN__` builds as `ApiKind::WebGL`), so they are only built/registered for non-Emscripten configurations.

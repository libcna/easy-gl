# Developers

## C++

Allowed and encouraged:

- RAII
- move-only resource classes
- `enum class`
- `std::span`
- `std::string_view`
- simple templates
- simple concepts where they improve type safety
- `constexpr if` for typed dispatch when needed

Use carefully:

- `std::ranges`, only for simple utility code
- `consteval`, only for small compile-time validation helpers

Do not introduce:

- C++ modules
- C++26-only features
- heavy template metaprogramming
- complex framework architecture
- unnecessary inheritance hierarchies

## Ownership model

OpenGL resource classes in easy-gl should use RAII.

Typical classes:

```cpp
class Texture;
class Buffer;
class Shader;
class Program;
class VertexArray;
class Framebuffer;
class Renderbuffer;
```

Resource classes should usually be:

- non-copyable
- movable
- automatically destroyed in the destructor
- explicit about ownership

Example rule:

```cpp
Texture(const Texture&) = delete;
Texture& operator=(const Texture&) = delete;
Texture(Texture&&) noexcept = default;
Texture& operator=(Texture&&) noexcept = default;
```

Do not silently copy OpenGL ownership.

## Rules



**Resource ownership model:**
- Every GL object class holds `handle_` (unsigned int) from `GenerationTracked`.
- Destructor calls `destroy()` which calls the appropriate `glDelete*`.
- Move constructor/assignment zero out the source handle to prevent double-delete.
- `reset_handle_no_gl()` zeros without calling GL (used after context loss).

**meta-gl integration rules:**
- Always wrap `handle_` in the typed struct at call sites: `metagl::BufferId{handle_}`.
- `UniformLocation{location}` and `AttribLocation{index}` must be explicit.
- Never call raw `glXxx()` if meta-gl already wraps it.

**Context lifecycle:**
- `ResourceRegistry` implements `metagl::ContextListener`.
- On context loss: `OnContextLost()` calls `release_gl_handle_only()` on all registered resources.
- On context restore: `OnContextRestored()` calls `recreate_gl_resource()`.
- `ResourceRegistration` (T1) provides RAII auto-register/deregister.

**Stable boundaries (do not break):**
- Public header API — downstream projects depend on it.
- `GenerationTracked` base — all resource classes inherit it.
- meta-gl is the only low-level GL dependency; no raw GL includes in easy-gl headers.

## Relationship to meta-gl

easy-gl may call only meta-gl functions, not raw OpenGL functions.  
Direct raw OpenGL calls are not acceptable. If meta-gl does not yet expose a needed operation, consider whether the missing operation belongs in meta-gl.  
Low-level OpenGL details must not be exposed in the high-level API.

## API style

Keep easy-gl easy to use.

Good:

```cpp
Texture texture = Texture::create2D(width, height, format);
texture.setData(pixels);
texture.bind(target);                    // binds on texture unit 0
texture.active_bind(unit, target);       // binds on a specific texture unit
```

Good:

```cpp
Buffer vertexBuffer = Buffer::createVertexBuffer(vertices);
Program program = Program::fromSources(vertexShaderSource, fragmentShaderSource);
```

## Error handling

Use practical error handling appropriate for a high-level wrapper.

Allowed:

- exceptions, if the project already uses them
- explicit result types, if the project already uses them
- assertions for programmer errors
- logs for OpenGL/debug errors

Do not introduce a new global error-handling philosophy without checking existing project style first.

Do not force `std::expected` everywhere unless the project has already standardized on it.

## Class design rules

- Base class `detail::GenerationTracked` provides `handle_`, `generation_`, `is_created()`, `native_handle()`.
- meta-gl typed handles (`BufferId{handle_}`, `TextureId{handle_}`, etc.) are wrapped at every call site.
- `UniformLocation`, `AttribLocation` are typed structs — must be wrapped explicitly.
- `FramebufferAttachment::Color0` removed; use `metagl::to_framebuffer_attachment(metagl::ColorAttachment::Color0)`.

### Keep RAII classes focused

A resource class should manage one OpenGL resource type.

Avoid giant classes that manage many unrelated resources.

### Prefer composition to inheritance

Avoid complex class hierarchies unless there is a clear existing project pattern.

### Make binding explicit where it matters

Do not hide too much global OpenGL state mutation.

Convenience is good, but state changes should remain understandable.

### Use typed meta-gl enums

Use meta-gl enum classes and handle types in easy-gl APIs where appropriate.

This keeps the high-level API aligned with the low-level type-safe wrapper.


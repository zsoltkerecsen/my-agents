# C++: stack specifics

Load when the profile's stack includes C or C++.

## Build and checks
- Compile with warnings as errors (`-Wall -Wextra -Werror` or the project's equivalent) on every target in the build matrix.
- Run tests under sanitizers: AddressSanitizer and UndefinedBehaviorSanitizer always; ThreadSanitizer for concurrent code. Never disable a warning or sanitizer to hide a finding.
- clang-tidy and clang-format with the project's config are CI gates.

## Resources and ownership
- RAII everywhere; no owning raw `new`/`delete`. Ownership with `std::unique_ptr`; `std::shared_ptr` only when shared ownership is real.
- Non-owning views with `std::span` and `std::string_view`, never outliving their source.
- Ownership is visible in signatures; `[[nodiscard]]` where ignoring the result is a bug.

## Defined behaviour
- No signed overflow, uninitialized reads, out-of-bounds access, dangling pointers or invalidated iterators.
- No C-style casts; narrowing conversions explicit; `enum class`; `const` and `constexpr` by default.

## Errors and concurrency
- One error strategy per project (exceptions, `std::expected` or error codes), stated in the profile; never mixed.
- Shared state protected by a mutex or atomics; lock order documented; no data races.

## Performance and portability
- Measure before optimizing; when the brief has a performance requirement, prove it with a benchmark.
- No allocations or copies in hot paths without reason. Platform-specific code isolated behind one interface.
- A change to a public library interface states its ABI impact in the report.

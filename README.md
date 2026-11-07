# Compilation time benchmarks

This repository contains synthetic benchmarks of compilation and build times
across various programming languages with the goal to publicly quantify
performance claims.

Median of 11 runs. Passes of the same script differed by 10-20% on a busy
machine, so gaps smaller than that mean little.

## Language results

| Language                 | Seconds |
| ------------------------ | ------- |
| C#                       | 0.966   |
| Cheby native             | 0.329   |
| Cheby native, std cached | 0.230   |
| Cheby check              | 0.138   |
| Cheby check, std cached  | 0.036   |
| Elixir                   | 0.529   |
| Elm                      | 1.080   |
| Erlang                   | 0.411   |
| Gleam v1.17.0 Erlang     | 0.443\* |
| Gleam v1.19.2 Erlang     | 0.336   |
| Gleam v1.19.2 JavaScript | 0.085   |
| Go                       | 0.435   |
| Java                     | 0.454   |
| Rust                     | 0.806   |
| TypeScript 6             | 1.763   |
| TypeScript 7             | 1.273   |

\* From an earlier run, not measured again with the rest.

Versions: Cheby 0.0.0 (`3ef77f0` with uncommitted changes, release build), Java
OpenJDK 27.0.1, Gradle 9.8.2, Dotnet 10.0.403, Rebar 3.28.0, Erlang 29 (ERTS
17.1.1), Elixir 1.20.5-otp-29, Elm 0.19.3, Go 1.27.3, Rust 1.99.0, Node 26.13.0,
TypeScript 6.0.3 and 7.0.2. Apple M3, on AC power.

Cheby native is `cheby build`: a cold build cache and a linked native
executable. `cheby build` compiles only the modules that `main` reaches, so
`main` calls one function from each module. Cheby check is `cheby check`, which
type-checks every module and generates no code. The scripts expect `cheby` on
`PATH`.

An empty cache makes Cheby compile its standard library first, which a project
pays once per machine, toolchain and settings. The std cached rows fill the
cache with `std-fill`, a package that does nothing, outside the timed command,
so they time the project's own work. Both Cheby native rows are the median of
four passes of 11 runs.

Not every row does the same work. Cheby native links an executable, while Go and
Rust build libraries and link nothing, and C# builds a library assembly. Elm's
project is about 50,000 lines and the others are about 10,000.

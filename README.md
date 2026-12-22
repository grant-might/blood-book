<h1 align="center">BLOOD</h1>

<p align="center"><strong>The Complete Guide</strong><br>
A complete, verified 198-page community guidebook for the Blood programming language.</p>

<p align="center">
  <a href="./Blood%20-%20The%20Complete%20Guide.pdf"><strong>Download the PDF</strong></a>
  &nbsp;·&nbsp;
  <a href="https://grant-might.github.io/blood-book/">Read the landing page</a>
</p>

<p align="center"><sub>Community Guidebook · Blood 0.0.19 · December 2026</sub></p>

---

## About the book

**Blood: The Complete Guide** teaches the Blood programming language from first project to advanced systems work. It is compiled from Blood's public documentation, website, built-in guides, and released examples, then checked against the released Blood 0.0.19 compiler.

- **198 pages**, **5 parts**, **16 chapters**, **7 appendices**
- Ownership without lifetimes, typed effects, structured concurrency, compile-time metaprogramming, native UI, FFI, WebAssembly, testing, verification, and performance
- Complete runnable examples compiled and tested on Blood 0.0.19
- Real compiler diagnostics, real test failures, and a full verification record in Appendix F

## Download

- **[Blood - The Complete Guide.pdf](./Blood%20-%20The%20Complete%20Guide.pdf)** (198 pages, about 1.9 MB)
- **[Landing page](https://grant-might.github.io/blood-book/)** with the official book cover, contents, verification summary, and full credits

## What's inside

| Part | Chapters |
|---|---|
| **I. Foundations** | 1 Getting Started · 2 The Language Core · 3 Ownership and Memory |
| **II. Effects, Data, and Correctness** | 4 Effects, Services, and Errors · 5 Bytes, Text, and I/O · 6 Concurrency and Parallelism · 7 Testing and Verification |
| **III. Libraries and Metaprogramming** | 8 Packages and the Standard Library · 9 Metaprogramming and Derives |
| **IV. Building Systems** | 10 Native UI and Terminal UI · 11 FFI, C ABI, and WebAssembly · 12 Performance and Profiling |
| **V. Craft, Reference, and Practice** | 13 Style, Naming, and Project Layout · 14 The Command Line and Toolchain · 15 Troubleshooting, Traps, and Limits · 16 Case Studies and Next Steps |

Appendices: A Language Quick Reference · B Standard Library Signature Index · C Compiler Diagnostics · D Captured Refusals · E Toolchain and Environment · F Verification Record · G Knowledge Base Map

## Verified examples

Every complete runnable example in the book was compiled and run on Blood 0.0.19.

- **86 book tests passing** across the core language, ownership, effects, bytes, concurrency, testing, the standard library, derives, and style
- **13 additional tests passing** for official examples, HTTP APIs, SQL rows, defaults, and `provide`
- **Native, C-ABI, and WebAssembly builds** exercised with a real C source, exported cdylib, generated header, and wasm outputs
- **Property tests that shrink** to small counterexamples, and an airlock model proved with the official `verify` package
- **9 deliberate refusals** captured verbatim from the compiler

UI examples are checked against the official UI documentation and compiler rules but were not launched on the verification host. Appendix F records what was run and what was not.

## Credits

**Blood was created by Kit Langton.**

This is an independent community guidebook. It is not an official publication and is not affiliated with or endorsed by the creator or maintainers.

Blood and its documentation are MIT licensed. The book's complete runnable examples were compiled and tested with Blood 0.0.19.

Third-party credits carried over from the Blood repository, including Unicode, notcurses, Project Wycheproof, Zstandard, libdeflate, Ghostty, musl, FDLIBM, Brotli, image-rs, tree-sitter-javascript, jsdiff, OpenCode, OpenTUI, Żmij, Dragonbox, 1BRC, Zoekt, and wayland-protocols, are listed with their licenses and copyright holders on the [landing page credits](https://grant-might.github.io/blood-book/#credits).

Typefaces: Source Serif 4 and Source Sans 3 by Adobe, and JetBrains Mono by JetBrains, used under the SIL Open Font License.

## Links

- [Landing page](https://grant-might.github.io/blood-book/)
- [Download the PDF](./Blood%20-%20The%20Complete%20Guide.pdf)
- [Upstream Blood repository](https://github.com/anomalyco/blood)

---

<p align="center"><sub>Community Guidebook · Covers Blood 0.0.19 · Not an official publication</sub></p>

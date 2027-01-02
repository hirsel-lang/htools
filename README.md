# htools

Reusable pure-Hirsel libraries (`packages/*`) and thin native CLI binaries (`tools/*`) covering the 16 CLI tools alongside [hgrep](https://github.com/hirsel-lang/hgrep) and [hjq](https://github.com/hirsel-lang/hjq).

Each CLI binary is a thin wrapper over a reusable `hirsel.ai/*` library (reusing `hirsel-lang/formats`, `hirsel-lang/glob`, `hirsel-lang/regex`, `hirsel-lang/markdown`, `hirsel-lang/html`, `hirsel-lang/term`, `hirsel-lang/snapshot`, `hirsel-lang/iroh` (`blake3`), `std.sha256`, and `hirsel-lang/cli`).

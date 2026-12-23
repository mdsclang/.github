# mdsclang

**Structured source that compiles to clean, deterministic Markdown.**

`mdsclang` is the organization behind **`mdsc`**, a zero-dependency compiler that turns structured `.mds` source files into idiomatic, Git-friendly `.md` output—built for READMEs, documentation hubs, and large-scale Awesome Lists.

## Repositories

| Repository | Status | Description |
|---|---|---|
| [`mdsc`](https://github.com/mdsclang/mdsc) | In development | Zero-dependency Go 1.24 compiler (`mdsc build`, `mdsc check`) |
| `spec` | Planned | Formal `.mds` grammar and language specification |
| [`vscode-mdsc`](https://github.com/mdsclang/vscode-mdsc) | In development | Syntax highlighting and editor support for VS Code |

## Why `.mds`?

Markdown is great for prose, but fragile for structure—aligned tables, badge rows, `<details>` blocks, tables of contents, and shared snippets across hundreds of repos. `mdsc` keeps your source clean and data-driven while emitting plain, portable `.md` that works everywhere (GitHub, static sites, editors, and CI).

## License

Code and tooling are released under the **MIT License** unless otherwise noted in an individual repository.

# tree-sitter-gpr

[![CI](https://github.com/grammar-grove/tree-sitter-gpr/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-gpr/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for GPR (GNAT Project) files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [brownts/tree-sitter-gpr](https://github.com/brownts/tree-sitter-gpr). Upstream changes are merged in by
hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

The grammar rules are adapted from the [GPR Language Kit Parser](https://github.com/AdaCore/gpr/tree/main/langkit) in
[AdaCore/gpr](https://github.com/AdaCore/gpr).

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

Upstream's work and our changes are under the [MIT License](LICENSE), with the upstream author's copyright retained. The
grammar rules adapted from AdaCore's GPR Language Kit Parser are under the
[Apache License 2.0 with LLVM Exceptions](LICENSE-Apache-2.0); [NOTICE](NOTICE) records the attribution.

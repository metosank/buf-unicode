# Unicode fork of buf

This repository is an **unofficial fork** of
[bufbuild/buf](https://github.com/bufbuild/buf), based on
[buf v1.75.0](https://github.com/bufbuild/buf/releases/tag/v1.75.0).

It builds a `buf` binary that accepts non-ASCII (Unicode) identifiers in
`.proto` files, by building against the patched
[`metosank/protocompile-unicode`](https://github.com/metosank/protocompile-unicode)
parser.

The npm package is [`@metosank/buf-unicode`](https://www.npmjs.com/package/@metosank/buf-unicode).
It installs a binary named `buf-unicode` (not `buf`) to avoid silently shadowing
the official CLI.

## Change

There is no patch to buf's own Go source. The build workflow checks out
`metosank/protocompile-unicode` and adds a local `replace` directive:

```bash
go mod edit -replace github.com/bufbuild/protocompile=./protocompile-unicode
```

## Important

- This is **not** an official Buf project and is not affiliated with or endorsed
  by Buf Technologies, Inc. "Buf" is a trademark of its respective owner.
- The modification and repository setup were produced with substantial **AI
  assistance**. Review the code before using it in production.
- Non-ASCII identifiers are a **non-standard** Protobuf extension. `.proto`
  files using them are not valid for stock `protoc`, stock `buf`, the Buf
  Schema Registry, or other language generators.
- Only use this with the matching Unicode-aware runtime and toolchain.
- The npm package supports **Linux x64, Linux ARM64, and Windows x64**.

## Publishing

`.github/workflows/publish-npm.yaml` is designed for npm trusted publishing.
The publish job runs automatically when a tag matching `v*-unicode.*` is pushed,
or manually when the `publish` workflow input is set to `true`. The tag must
match the version in `packaging/buf-unicode/package.json`, for example
`v1.75.0-unicode.4`. It publishes the package in `packaging/buf-unicode` with
the `latest` dist-tag.

## License

Apache-2.0, same as upstream. See [LICENSE](./LICENSE).

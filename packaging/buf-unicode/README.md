# @metosank/buf-unicode

> **Unofficial fork. Not affiliated with Buf Technologies, Inc.**
>
> This package contains a patched build of the `buf` CLI 1.75.0 that allows
> non-ASCII (Unicode) identifiers in `.proto` files. It is intended for use with
> [`@metosank/protobuf-unicode`](https://www.npmjs.com/package/@metosank/protobuf-unicode).
>
> **AI-assisted work:** most of the modification and packaging in this fork was
> produced with AI assistance. Review the code before using it in production.
>
> **Non-standard Protobuf:** these `.proto` files are not valid for stock
> `protoc`, stock `buf`, Buf Schema Registry, or other language generators.
>
> **Platforms:** Linux x64, Linux ARM64, and Windows x64. The package bundles
> all three binaries and selects one at runtime. macOS is not supported yet.

## What changed

The upstream build uses `bufbuild/protocompile`. In its experimental parser:

```diff
-RequireASCIIIdent:     true,
+RequireASCIIIdent:     false,
```

The patched `buf` binary is built with:

```bash
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/buf-unicode ./cmd/buf
```

Everything else is the upstream 1.75.0 source.

## Usage

```bash
npm install --save-dev @metosank/buf-unicode
npx buf-unicode generate
```

The binary is installed as `buf-unicode` (not `buf`) so it does not silently
shadow the official `buf` CLI. Supported platforms: Linux x64, Linux ARM64, and
Windows x64. macOS is not supported yet.

## License

Apache-2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE).

Upstream: <https://github.com/bufbuild/buf>

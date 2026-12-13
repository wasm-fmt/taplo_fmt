[![Test](https://github.com/wasm-fmt/taplo_fmt/actions/workflows/test.yml/badge.svg)](https://github.com/wasm-fmt/taplo_fmt/actions/workflows/test.yml)

# TOML formatter for WebAssembly

Format TOML with Taplo.
Use the JavaScript API or [load the component](#component-hosts) in a host such as Wasmtime.

## Install

[![npm](https://img.shields.io/npm/v/@wasm-fmt/taplo_fmt?color=de591b)](https://www.npmjs.com/package/@wasm-fmt/taplo_fmt)

```bash
npm install @wasm-fmt/taplo_fmt
```

[![jsr.io](https://jsr.io/badges/@fmt/taplo-fmt?color=de591b)](https://jsr.io/@fmt/taplo-fmt)

```bash
npx jsr add @fmt/taplo-fmt
```

## Usage

### Node.js, Deno and Bun

```javascript
import { format } from "@wasm-fmt/taplo_fmt";

const input = `name = "example"
version = "0.1.0"
[dependencies]
serde = "1.0"`;

const formatted = format(input);
console.log(formatted);
```

Pass an options object to customize formatting.

```javascript
import { format } from "@wasm-fmt/taplo_fmt";

const input = `name = "example"
version = "0.1.0"
[dependencies]
serde = "1.0"`;

const formatted = format(input, {
	column_width: 80,
	indent_entries: true,
	align_entries: true,
	align_comments: true,
});
console.log(formatted);
```

### Web

Call `init()` once before formatting. It fetches `taplo_fmt_bg.wasm` relative to the web module.

```javascript
import init, { format } from "@wasm-fmt/taplo_fmt/web";

await init();

const input = `name = "example"
version = "0.1.0"
[dependencies]
serde = "1.0"`;

const formatted = format(input);
console.log(formatted);
```

### Vite

```javascript
import init, { format } from "@wasm-fmt/taplo_fmt/vite";

await init();
console.log(format("answer=42"));
```

## npm entry points

- `.` selects `./node` for Node.js and Bun, `./bundler` for Deno and Webpack, and `./esm` by default.
- `./node` loads the core from disk on import.
- `./esm` and `./bundler` require support for Wasm source phase imports (`import source`).
- `./web` and `./vite` expose `init()` and `initSync(bytesOrModule)`.
- `./factory` exports `createFormatter(bytesOrModule)` to create an independent instance from the core Wasm.
- `./wasm` resolves to `taplo_fmt_bg.wasm`, the core used by the JavaScript bindings.
- `./component` resolves to `taplo_fmt.component.wasm` for Component Model hosts.

JSR exposes `@fmt/taplo-fmt` and its `/node`, `/esm`, `/bundler`, `/web` and `/factory` subpaths.

## Component hosts

Choose a [GitHub release](https://github.com/wasm-fmt/taplo_fmt/releases) that includes `taplo_fmt.component.wasm`
or extract `package/taplo_fmt.component.wasm` from the npm tarball.
Load this file directly in Wasmtime. It embeds `taplo_fmt_bg.wasm` and runs without Node.js.

The component implements the [Bridge `plugin` world](https://github.com/wasm-fmt/bridge/blob/v0.2.1/wit/bridge.wit)
from `wasm-fmt:bridge@0.2.0` and requires no host imports.

Call `formatter.format` with `ranges` set to `none` for a whole file. Set `config` to `none` for defaults
or encode a JSON object such as `{"align_entries":true}` as UTF-8 bytes for the `inline` variant.

## Build from source

Install Rust with rustup, Node.js (see `.node-version`) and [just](https://just.systems/).
Run these commands from the repository root to build both Wasm files and the JS bindings in `pkg/`.

```sh
npm install --ignore-scripts --no-package-lock
version=$(node -p 'require("./package.json").devDependencies["@wasm-fmt/bindgen"]')
cargo install wasm-fmt-component --locked --version "$version"
just build
just test-node
```

## Credits

[Taplo](https://github.com/tamasfe/taplo) was created by [Ferenc Tamás](https://github.com/tamasfe).

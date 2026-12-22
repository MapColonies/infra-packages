# tsconfig

> Shared TypeScript config for MapColonies

## Install

```bash
npm install --save-dev @map-colonies/tsconfig @types/node
```

The config requires [TypeScript](https://www.typescriptlang.org/) 5.9 or later.

## Usage

`tsconfig.json`

```json
{
  "extends": "@map-colonies/tsconfig/<wanted tsconfig file>"
}
```

## Available files

- `tsconfig-app.json` - For use in services like ts-server-boilerplate
- `tsconfig-library.json` - For use in libraries published to npm
- `tsconfig-build.json` - Build-only preset that sets `rootDir` to `${configDir}/src`. Extend it from `tsconfig.build.json` together with the package `tsconfig.json`: `"extends": ["./tsconfig.json", "@map-colonies/tsconfig/tsconfig-build"]`
- `tsconfig-base.json` - The base tsconfig file

## Upgrading to 3.0.0

- Requires TypeScript 5.9 or later.
- `types` is now `["node"]`, so other `@types/*` packages are no longer loaded automatically. Using jest globals? Set `"types": ["node", "jest"]`. Your list replaces ours, so keep `node`.
- Install `@types/node` as a dev dependency.
- Using `@map-colonies/config`? Upgrade to 4.0.2 or later, or `config.get()` returns `any`, and `tsc` won't report it.
- TypeScript 6: in `tsconfig.build.json` use `"extends": ["./tsconfig.json", "@map-colonies/tsconfig/tsconfig-build"]`. TS 6 also deprecates `baseUrl` and errors on it: remove it and prefix `paths` with `./`.

## Resources

- [TypeScript TSConfig Reference](https://www.typescriptlang.org/tsconfig)
- [What is a tsconfig.json](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html)

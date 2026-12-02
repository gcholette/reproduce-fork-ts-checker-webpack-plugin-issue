# fork-ts-checker-webpack-plugin 9.2.3 failure

Would previously silently fail on `The "path" argument must be of type string. Received undefined`, but now fails the whole build.

Minimal repro (typescript + webpack + the plugin only).

## Steps

```sh
pnpm install          # plugin pinned to 9.2.3
pnpm run build        # exit 1
pnpm add -D -E fork-ts-checker-webpack-plugin@9.2.2
pnpm run build        # same TypeError is logged, but exit 0
```

## Actual

- 9.2.2: `TypeError: The "path" argument must be of type string. Received undefined` is logged, webpack says `compiled successfully`, exit 0.
- 9.2.3: same TypeError, now pushed into `compilation.errors` (new `hooks.error` tap from #910), `compiled with 1 error`, exit 1.

The type check itself never runs in either version; the checker worker crashes silently in 9.2.2.

## Cause (our analysis)

With `typescript: { build: true }` the worker uses TS's solution builder. For a tsconfig that is not
`composite`/`incremental` and has no `tsBuildInfoFile`, TS computes an `undefined` buildinfo path in
`getUpToDateStatusWorker` and calls `host.getModifiedTime(undefined)`. The plugin's file system then calls
`path.normalize(undefined)`:

```
path.normalize(undefined)
 at getRealPath        lib/typescript/worker/lib/file-system/real-file-system.js:130
 at realPath           .../real-file-system.js:61
 at readStats          .../passive-file-system.js:19
 at getModifiedTime    lib/typescript/worker/lib/system.js:75
 at getModifiedTime    lib/typescript/worker/lib/host/watch-solution-builder-host.js:31
 at getModifiedTime    typescript/lib/typescript.js:7325
 at getUpToDateStatusWorker  typescript.js:135652
```

Adding `"composite": true` to the tsconfig avoids the error (and the type check then actually runs).
Possibly related: #865.

## Environment

fork-ts-checker-webpack-plugin 9.2.3 (OK-ish on 9.2.2), typescript 5.9.3, webpack 5.101.2, webpack-cli 6.0.1,
node v24.22.3, pnpm 11.29.0, Linux (WSL2).

Plugin options: `{ typescript: { configFile: './tsconfig.json', build: true, mode: 'write-dts' } }`

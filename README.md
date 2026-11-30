# Force-ignored folder is still indexed through import resolution

Biome 2.6.9. When a project rule is enabled (here `noImportCycles`), `"!!**/node_modules"` in `files.includes` does not stop the scanner from indexing files inside `node_modules` that it reaches by resolving imports. `"!!**/node_modules/**"` does.

## Steps

```sh
npm install
npx biome lint --log-level=tracing --log-kind=json --log-file=biome.log src/index.ts
grep -o '"path":"[^"]*node_modules[^"]*"' biome.log | sort -u | wc -l
```

This prints 95: the `zod` type declarations reached from `src/index.ts`. Without the ignore pattern it prints 107, so the pattern only keeps out the files found by walking the folder.

Change `"!!**/node_modules"` to `"!!**/node_modules/**"` in `biome.json` and run the last two commands again. This prints 0.

Then run:

```sh
npx biome lint --write biome.json
```

The safe fix of `useBiomeIgnoreFolder` rewrites `"!!**/node_modules/**"` back to `"!!**/node_modules"`.

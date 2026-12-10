# storage-layout-symlink-11-29-1

## Probe metadata

- **Pattern:** transitive-chain
- **Categories:** storage_layout, tree_structure
- **pm_version_under_test:** 11.29.1
- **pnpm lockfile version:** v9 (`lockfileVersion: '9.0'`)

## What this probe tests

pnpm 11.29.1 changed how package tarballs are read from the
content-addressable store (aligning with npm's read path) and
altered how node_modules symlinks/junctions are created during
install.

This project exercises a 2-level transitive chain
(`debug → ms`, `is-odd → is-number`) under the `isolated`
node-linker, so both the CAS read path and the symlink wiring
for build-script resolution order are covered.

## Dependency chains

| Chain | Type |
|---|---|
| `debug@4.3.4` → `ms@2.1.3` | production |
| `is-odd@3.0.1` → `is-number@6.0.0` | dev |

`ms@2.1.3` is also listed as a direct production dependency of
the root so the same resolved version appears at two graph
positions: once as a root-level direct dep and once as a
transitive of `debug`. Mend must report exactly one node for
`ms@2.1.3` with correct parent attribution.

## Expected dependency tree summary

- Root direct dependencies: `debug@4.3.4`, `ms@2.1.3` (prod);
  `is-odd@3.0.1` (dev).
- `debug@4.3.4` has one child: `ms@2.1.3`.
  (`supports-color` is an optional peer not installed in this
  project, so it must NOT appear in the tree.)
- `ms@2.1.3` has no children.
- `is-odd@3.0.1` has one child: `is-number@6.0.0`.
- `is-number@6.0.0` has no children.

All packages come from the public npm registry.

## Mend config

Bucket A — `js-pnpm` has no dynamic version detection from the
manifest. `.whitesource` pins `pnpm: "11.29.1"` and
`node: "20.11.1"` exactly. `configMode` is `"AUTO"` because no
`whitesource.config` ships with this probe.

No additional dimensions (no branch scoping, no resolver-toggle,
no project-token override) are needed for this probe.

## Lockfile format notes

The lockfile uses the v9 split-section format required by
pnpm 9+:

- `importers` — which versions the root project directly
  declares.
- `packages` — resolution metadata (integrity, engines, peer
  dependency declarations). Contains NO dependency edges.
- `snapshots` — dependency wiring. `debug@4.3.4` snapshot
  lists `ms: 2.1.3` as a dependency. `supports-color` is
  absent from the snapshot because it is an optional peer
  that this project does not install.

Mend failure modes this probe is designed to surface:

1. Reading dep edges from `packages` instead of `snapshots`
   (a v9 parsing regression) → zero transitives reported.
2. Promoting `ms` to two separate entries (once as direct,
   once as transitive) instead of one shared node.
3. Injecting the uninstalled optional peer `supports-color`
   into the tree from the `packages` peer-declarations block.

---
"@usequark/quark-create-app": patch
---

Clear the six advisories CI's audit gate started reporting against scaffolded projects: add
override floors for `effect >=3.22.1 <4` (GHSA-7589-6fvf-x4pw), `cross-spawn >=7.1.0 <8`
(GHSA-ghv9-86vm-4v8m), `ws >=7.5.14 <8` and `ws >=8.23.0 <9` (the 7.x and 8.x lines of
GHSA-37g9-w4hg-h9qr), `node-forge >=1.4.4` (GHSA-w73w-hhm4-q25p) and `terser >=5.51.3 <6`
(GHSA-6jpm-p5cq-9q44). The `pnpm-workspace.yaml` override floors are copied verbatim into the
scaffold template and the lockfile is refreshed; no source API changed.

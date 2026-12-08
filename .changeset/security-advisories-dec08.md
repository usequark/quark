---
"@usequark/quark-create-app": patch
---

Raise the `fast-xml-parser` override floor to `>=5.12.1` (GHSA-7cfw-w2rf-f3jc, ReDoS in
XMLValidator) and the `minimatch` floor to `>=11.0.10` (GHSA-3924-r96c-gp9w, proto-key bypass
of the shared matcher cache). Both vulnerable copies arrive transitively (`@aws-sdk/xml-builder`
and the Expo build toolchain), so the fix is `pnpm-workspace.yaml` override floors copied
verbatim into the scaffold template plus a lockfile refresh; no direct dependency changed.

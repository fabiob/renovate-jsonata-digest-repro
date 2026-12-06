# renovate-jsonata-digest-repro

Minimal reproduction for a Renovate bug in the `custom.jsonata` manager: when an update changes **both** `currentValue` and `currentDigest`, and the dependency name does not appear anywhere in the file, the update is silently dropped.

- Renovate version tested: `45.16.2` (also reproduced on `45.14.1`)
- Discussion: https://github.com/renovatebot/renovate/discussions/48669

## Files

- `renovate.json` — a single `custom.jsonata` manager extracting `currentValue` (a TeamCity version) and `currentDigest` from `app.yaml`. The dependency name comes from `depNameTemplate`, so `jetbrains/teamcity-server` does not appear in the parsed file.
- `app.yaml` — pins `jetbrains/teamcity-server` at `2026.2.3` with the digest of that tag. `2026.3` is published with a different digest, so the update changes both fields.

## Current behavior

Renovate detects the update. `--dry-run=lookup` shows it, and the PR body lists `jetbrains/teamcity-server 2026.2.3 → 2026.3`:

```json
"currentValue": "2026.2.3",
"currentDigest": "sha256:4031b996bba10d51c67c5c8e61d31ec3c39d9ea49cd91510a9f8c9e5e26e5c7c",
"updates": [{ "newVersion": "2026.3", "newValue": "2026.3",
              "newDigest": "sha256:53a25e5d11dfa0480d7b7654d44254f838db483d6d3bda37cd4fa23e7e872cc7" }]
```

But the created branch contains **no change to `app.yaml`**. The only trace is an info-level log line:

```
INFO: Cannot find replaceString in current file content. Was it already updated? (packageFile=app.yaml)
```

## Expected behavior

The branch should rewrite both tokens:

```diff
 spec:
-  version: "2026.2.3"
+  version: "2026.3"
   image:
     # The digest is the build identity: JetBrains republishes the same tag on rebuilds.
-    digest: "sha256:4031b996bba10d51c67c5c8e61d31ec3c39d9ea49cd91510a9f8c9e5e26e5c7c"
+    digest: "sha256:53a25e5d11dfa0480d7b7654d44254f838db483d6d3bda37cd4fa23e7e872cc7"
```

## Why

In `doAutoReplace()` (`lib/workers/repository/update/branch/auto-replace.ts`), a dep without `replaceString` whose update changes both the value and the digest takes the per-field path. That path computes its search position with `firstIndexOf(content, depName, currentValue)`, which returns `-1` when `depName` is absent from the file — even though `currentValue` is present — so the file is returned unchanged.

The `custom.jsonata` manager cannot provide a `replaceString`: it is not part of `validMatchFields`.

## What already works

- Version-only update: `replaceString` falls back to `currentValue`, found in the file.
- Digest-only update: `replaceString` falls back to `currentDigest` (see discussion #41735, fixed by #42840).
- Value+digest update when the manager provides a `replaceString` — e.g. the same dependency declared with a `custom.regex` manager whose match spans both tokens.
- `autoReplaceStringTemplate` on the jsonata manager does not help (supported since #43535): the per-field path ignores it.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/48669

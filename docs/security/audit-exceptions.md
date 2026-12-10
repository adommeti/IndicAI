# Accepted `pip-audit` findings

Every entry here is a vulnerability the audit reports and CI is told to ignore. An entry is a
claim that someone checked reachability and decided; it is not a way to make CI quiet. Each one
names the advisory, why this repository is not exposed, and what would remove the exception.

Re-read this file whenever a dependency moves. An exception that was true for one version is not
automatically true for the next.

## PYSEC-2026-4372 … 4384 — `virtualenv` (13 advisories, development tooling only)

- **IDs:** PYSEC-2026-4372, -4373, -4374, -4375, -4376, -4377, -4378, -4379, -4380, -4381,
  -4382, -4383, -4384.
- **Present at:** `virtualenv` 21.14.5, pulled in only by `pre-commit` in the workspace's `dev`
  dependency group (`uv tree --invert --package virtualenv`). It is not a dependency of any app or
  of `indic-platform`, and it is not installed in any image.
- **Fixed in:** 21.14.9 / 21.14.10 — which require `packaging>=26.3`, while every Langfuse 3.x
  release (`indic-platform` pins `langfuse>=3,<4`) requires `packaging<26`. The lock cannot hold
  both, so the fixed versions are unreachable without a Langfuse major upgrade.

**What the advisories are.** Activation-script quoting (bash/xonsh prompt text becoming syntax),
seed-wheel cache handling, `pyvenv.cfg` parsing, symlink and directory-permission handling when
`virtualenv` creates or deletes an environment. Each needs an attacker who controls the arguments,
the target path, the prompt text or the shared app-data cache of a `virtualenv` invocation.

**Why this repository is not exposed.** `virtualenv` runs only when `pre-commit` builds a hook
environment, on a developer machine or a CI runner, with paths and prompt text that `pre-commit`
generates itself under the user's own cache directory. No service, worker or request path ever
creates an environment, and nothing user-supplied reaches a `virtualenv` call.

**What would remove this exception.** Moving to Langfuse 4 (changes the span sink in
`platform/obs/langfuse.py`, so it is its own piece of work), or a Langfuse 3.x release that allows
`packaging>=26`. Then drop the ignores in all three places and let the lock float forward.

## Removed: PYSEC-2026-3740 — `nltk`

`pipecat-ai` 1.18 (moved from 1.10 to pick up `pillow` 13.0.0's fixes) segments sentences with
`sentencex` and no longer depends on `nltk`, so the package and its advisory are out of the tree.
The runtime `punkt_tab` download it carried went with it.

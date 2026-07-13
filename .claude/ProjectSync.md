# ProjectSync

The contract between this repo and `/project-sync`. One per repo — never one per package.

## Settings

| Key | Value | Notes |
|---|---|---|
| `visibility` | `public` | GitHub + VS Code Marketplace. **Every file here is read by strangers**: no local paths, no personal or business context, no prose referencing private config. The `@~/.claude/…` import lines are fine — directives, not narrative. |
| `asyncGitMode` | `ignored` | **Mandatory for a public repo** — committing `.async/` would publish raw thought-dumps. Consequence: async state does not sync PC↔laptop here. Correct trade. |
| `projectType` | `typescript` | npm / `vsce` extension. |
| `packages` | `.` (typescript) | Single npm package. |

## Deviations

- **Uses `session-start-minimal.sh`, not the Dart hook.** No Dart/Flutter toolchain is
  needed; the hook only wires the sibling `Claude` repo into `~/.claude` so the
  `@~/.claude/…` imports resolve in web sessions. Without it a web session silently
  runs with no conventions at all.

- **No `analysis_options.yaml`, no lints, no conventions plugin.** TypeScript project —
  the Dart baseline does not apply. Conventions come from
  `@~/.claude/typescript-conventions.md`, enforced by ESLint/`tsc` and review.

- **`.editorconfig` sets a 4-space indent**, matching the house style, which differs
  from the npm/TS ecosystem default of 2. Deliberate — see the global conventions.

- **Sibling-parity rule with `DartFormatJetBrainsPlugin`.** Features land in both
  plugins in the same release window; naming, settings and behaviour should match.

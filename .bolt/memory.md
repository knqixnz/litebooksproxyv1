# Project memory

## Product intent & audience

- Server application that runs as-is with no compile/build phase; code is executed directly.
- Includes linting, source integrity checks, and a test suite (386 tests).
- Broader product intent and audience not yet established from available context.

## Brand personality & voice

- Not established from available context.

## Visual design & UX direction

- No visual design or UX context available yet.

## Decisions, constraints & rationale

- **Package manager: pnpm** with workspace setup.
- **Deployment environment provides pnpm 8.15.6**, not pnpm 10. Engine requirement relaxed to match deployment environment instead of requiring a global pnpm upgrade. Rationale: avoids trading one failure for another; deployment environment is the constraint.
- **Security overrides moved from separate pnpm workspace config into `package.json`** because pnpm 8 reads overrides from `package.json`, while pnpm 10 used the separate workspace file. This keeps dependency security pins enforced under pnpm 8.
- **Lockfile regenerated in pnpm 8-compatible format**; missing workspace declaration added for pnpm 8 compatibility.
- **Corepack used to pin pnpm version** to match the deployment environment.
- **Build script added** (`npm run build`) that runs the project's source integrity check. Rationale: deployment pipeline requires a `build` step, but the project has no compile phase; the integrity check validates 55 items (scripts, inline code blocks, data files) for syntax and JSON errors and completes cleanly.
- **Verification after fixes:** lint clean, source integrity check clean, all 386 tests pass under pnpm 8; build script runs successfully.

## Open questions & assumptions

- Assumption: deployment environment will continue providing pnpm 8.15.6; if upgraded, engine requirement may need revisiting.
- Assumption: pnpm 8-compatible lockfile format is acceptable across all team/CI environments.
- Assumption: using the source integrity check as the build step satisfies the deployment pipeline's expectations; if a real artifact or bundle is later required, a different approach will be needed.
- Question: should the project eventually upgrade to pnpm 10 once the deployment environment supports it, or remain pinned to pnpm 8?
- Question: are there other deployment or CI environments with different pnpm versions to consider?
- Question: does the deployment pipeline expect additional steps beyond build (e.g., start, test)?
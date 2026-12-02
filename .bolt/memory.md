# Project memory

## Product intent & audience

- Deployable project with linting, source integrity checks, and a test suite (386 tests).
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
- **Verification after fix:** lint clean, source integrity check clean, all 386 tests pass under pnpm 8.

## Open questions & assumptions

- Assumption: deployment environment will continue providing pnpm 8.15.6; if upgraded, engine requirement may need revisiting.
- Assumption: pnpm 8-compatible lockfile format is acceptable across all team/CI environments.
- Question: should the project eventually upgrade to pnpm 10 once the deployment environment supports it, or remain pinned to pnpm 8?
- Question: are there other deployment or CI environments with different pnpm versions to consider?
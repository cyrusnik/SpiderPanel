# Project memory

## Product intent & audience

- Project is a Python (FastAPI) web application deployed via Dockerfile; it is not a Node.js project.
- User deploys through an automated platform that detects project type and runs build steps.

## Brand personality & voice

- Explanations should be plain-language, step-by-step, and user-friendly (analogy-level clarity, minimal jargon).

## Visual design & UX direction

- (No inferred design/UX context yet.)

## Decisions, constraints & rationale

- Deployment misdetected the app as Node.js because a stray, empty `package-lock.json` existed at the project root; the platform then ran `npm run build` and failed with ENOENT (`/home/project/package.json`).
- Fix applied: removed the stray lockfile and added a minimal `package.json` whose build script is a no-op, so automatic Node detection resolves harmlessly while the real build/run goes through Dockerfile and Python.
- Rationale: keep the deploy platform satisfied without converting the project into a Node app.
- Verified by re-running the previously failing build command successfully.

## Open questions & assumptions

- Assumption: Dockerfile fully handles build and runtime; no Node tooling is actually needed.
- Unknown: whether the deployment platform can be explicitly told the language/runtime to avoid misdetection in future.
# compute-e2e-bad-lockfile

Prisma Compute build-runner e2e fixture. `package-lock.json` is intentionally
out of sync with `package.json` (missing `@hono/node-server`), so the frozen
install (`npm ci`) fails. **Expected: `failed`, `failureClass: user`.**

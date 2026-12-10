# Supply-Chain Hygiene & `realpath` Containment

## Symlink-Safe Path Containment (`realpath`)

Resolve symlinks *before* validating containment against an explicit allowlist of root directories:

```typescript
import { realpath, readFile } from 'node:fs/promises';
import { resolve, relative, isAbsolute, join, sep } from 'node:path';

const ALLOWED_ROOTS = ['/var/lib/myapp/sessions']; // allowlist, not regex
const MIN_DEPTH = 1;                               // never target a root itself

async function resolveDeletable(candidate: string, expectedOwner: string) {
  const target = await realpath(resolve(candidate)); // resolve symlinks BEFORE check
  const inRoot = ALLOWED_ROOTS.some((root) => {
    const rel = relative(root, target);
    if (rel === '' || rel === '..' || rel.startsWith(`..${sep}`) || isAbsolute(rel)) return false;
    return rel.split(sep).length >= MIN_DEPTH;
  });
  if (!inRoot) throw new Error(`refusing: outside allowed roots (${target})`);

  const owner = await readFile(join(target, '.owner'), 'utf8').catch(() => null);
  if (owner?.trim() !== expectedOwner) throw new Error(`refusing: unproven owner (${target})`);
  return target;
}
```

**Caveats:**
- An `.owner` marker is self-attestation unless integrity-protected; `expectedOwner` must come from authenticated state.
- Returning a path still leaves a TOCTOU check/use window if an untrusted process can swap ancestor directories between check and use; prefer descriptor-based no-follow operations where available.

## `pnpm` & Package-Manager Install-Script Gate

Locate the installation boundary (workspace root or project root) and enforce frozen lockfiles + install-script approvals:

| Package Manager | CI Install | Advisory Audit | Script Gate |
|---|---|---|---|
| `pnpm` 11+ | `pnpm install --frozen-lockfile` | `pnpm audit` | `pnpm approve-builds`, commit `allowBuilds`; `strictDepBuilds: true` default |
| `pnpm` 10.x | `pnpm install --frozen-lockfile` | `pnpm audit` | Explicit `allowBuilds` or `onlyBuiltDependencies`, set `strictDepBuilds: true` |
| `pnpm` legacy | `pnpm install --frozen-lockfile --ignore-scripts` | `pnpm audit` | Keep scripts disabled unless explicitly reviewed |
| `npm` 11.18+/12+ | `npm ci` | `npm audit` | `strict-allow-scripts=true` + `npm install-scripts ls` |

Never discover dependency lifecycle scripts by running an unguarded install first. Bootstrap with scripts disabled, inspect script source + pinned version, commit the narrowest allowlist, then run a clean frozen install.

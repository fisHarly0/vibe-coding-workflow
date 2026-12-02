# 13 · Repository Standardization, Modularity & Release Readiness

Portable summary of repository readability, modularity boundaries, cross-tool degradation, and three-tier release readiness gates (L1 / L2 / L3).

## 1. Five Maintainability Pillars

1. **Human + AI Entry Points**: Maintain `README.md` (30-second setup, architecture map, test commands) and `AGENTS.md` (exact build/lint/test commands, module boundaries, commit rules).
2. **Modular Boundaries**:
   - Core/domain modules must not depend backward on UI, CLI, or storage adapters.
   - Cross-module imports go through explicit public entry files, not private internals.
   - Single source files over ~500 lines trigger a modularity split review.
   - Record major architectural trade-offs as short ADRs under `docs/adr/`.
3. **Standard Delivery Contracts**: Use Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`), Semantic Versioning, `CHANGELOG.md` (Keep a Changelog), and `.env.example` whenever environment variables are required.
4. **Security & Supply-Chain Baseline**: Never commit real `.env` files, API tokens, private keys, or internal machine paths; commit lockfiles; include `LICENSE` and `SECURITY.md` for public repos; apply least-privilege `permissions` and pinned actions in CI.
5. **Rule Budget & Review Expiry**: Keep quick-reference cards concise (`<= 60` lines) and main workflows bounded (`<= 300` lines). Every "pilot / unverified" rule should carry a review date so unused rules are pruned instead of accumulating indefinitely.

## 2. Cross-Tool Capability Degradation

When switching across coding agents or hosts, never fake compliance or relax release gates:

| Capability | Default Path | Fallback When Unavailable | Mandatory Disclosure |
|---|---|---|---|
| Repo Cognition Index | Use host MCP/CLI read & maintain pipeline | Read source and configs directly (CLI read-only checks if present) | Never hand-edit index via regex; mark index maintenance pending |
| Real Browser Verification | Verify user flows in a real browser with evidence | Run build, typecheck, unit, and API tests | Mark UI behavior explicitly as unverified |
| Independent Review | Use an independent review session or read-only reviewer | Run author self-review and list blind spots | High-risk releases remain blocked without independent review |
| Sandbox / FS Boundaries | Operate within granted paths | Request missing permission explicitly | Never bypass sandbox boundaries; mark skipped checks |

## 3. Three-Tier Release Readiness Gates

| Tier | Target | Hard Gates (FAIL Blocks) | Recommended Warnings (WARN) |
|---|---|---|---|
| **L1 · Internal Repo** | Long-lived personal/internal main branch | `README.md`, `.gitignore`, no tracked `.env`, zero secret/token patterns | Lockfile present, source files `<= 500` lines, `AGENTS.md` ready |
| **L2 · Production / Delivery** | Deployed service, web/desktop app, or CLI | All L1 + `.env.example` (if env used) + real entry-point verification + rollback/backup path | Automated test command, ADRs for key choices, modular boundaries |
| **L3 · Public Open Source** | Public GitHub release | All L2 + `LICENSE` + `CHANGELOG.md` + `SECURITY.md` + sanitization pass (zero local machine paths or leaked secrets) | Pinned CI actions, least-privilege tokens, release notes matching tag |

## 4. Automated + Human Final Sign-Off

Automated scripts verify structure, sanitization, and static guardrails. Before L2/L3 release, still confirm:
1. End-to-end verification through real user entry points (including error and recovery paths);
2. Independent review findings resolved with evidence;
3. Verified backup or rollback path for existing users/data.

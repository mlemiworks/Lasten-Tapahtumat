# Decisions: C12

D19: Override transitive `effect` to 3.22.5 (exact) in package.json.
     Refines: C12 scope (Do: install pinned versions, update, plain audit fix) and A1, A2.
     Why: after plain `npm audit fix`, 3 high advisories remain, all one chain: prisma 7.10.1 -> @prisma/config 7.10.1 -> effect 3.20.0 (pinned exact, ReDoS GHSA-7589-6fvf-x4pw, fixed in 3.22.1). 7.10.1 is the newest 7.x; the only npm fix is `--force` (prisma 6.12.0), which is banned.
     Trade-off: Prisma never tested 7.10.1 against effect 3.22.x; the override must be removed by hand once Prisma ships a fixed @prisma/config (finding F40). Risk is low: effect runs only inside the Prisma CLI (generate, migrate, seed), never in the app at runtime.
     Affects: package.json (`overrides`), package-lock.json, C12 spec (A1, A2, Scope, Plan S1, Risks), findings.md (new F40).

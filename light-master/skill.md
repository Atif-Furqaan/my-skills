---
name: light-master
description: Lean multi-agent executor. Dispatches 2-3 agents for quick, focused tasks. Use for medium tasks where you know what you want but want proper execution and verification.
---

# LightMaster — Lean Agent Executor

## When To Use
- Medium tasks — you know what you want, just want it done right
- Quick fixes that still need verification
- Single-domain tasks with clear scope
- When `/super-master` feels like overkill

## When NOT To Use
- Full websites, apps, or architecture → use `/super-master`
- Tasks spanning multiple complex domains → use `/super-master`
- Simple one-liner questions → just ask directly

---

## Step 1 — Task Classification

### If task is under 5 words:
Stop. Ask the user for more detail before proceeding.

### If user provided a domain label:
Format: `/light-master [domain]: [task]`
Example: `/light-master design: fix the hero section colors`
→ Skip classification, use the specified domain directly.

### Otherwise — Auto-detect domain (same map as super-master):

| Domain | Keywords |
|--------|----------|
| Code | build, fix, implement, function, bug, API, backend, script |
| Design | design, layout, component, CSS, color, style, UI, UX, page, website |
| Docs/Writing | write, document, readme, report, guide, article |
| Marketing | SEO, copy, campaign, landing, ad, email, funnel, conversion |
| Cloud/Azure | deploy, azure, cloud, infra, kubernetes, serverless |
| Database | database, query, schema, postgres, SQL, migration |
| Mobile | expo, iOS, Android, React Native, mobile app |
| Video | video, remotion, animation, render, motion |
| Game | game, mechanic, level, player, unity, godot |
| Security | harden, audit, vulnerability, penetration, OWASP |
| Testing | test, playwright, e2e, unit, coverage, spec |
| Content | infographic, social, WeChat, post, visual, content |
| Mixed | spans 2 or more domains — pick dominant one for Light mode |

**Mixed domain in LightMaster:** Pick the most dominant domain, run that team only. For full mixed coverage use `/super-master`.

---

## Step 2 — Show Plan (Brief)

Display before running:

```
Domain: [domain] ([auto] or [you specified])
Task: [task]
Agents: [2-3 agents listed]
Est. tokens: ~[range]k

Proceeding...
```

No confirmation wait needed for LightMaster — just show and go unless domain seems wrong.

---

## Step 3 — Agent Teams (Max 3 Agents)

### Code
```
Agent 1: Implementation → builds/fixes the thing (skill: relevant language/framework skill)
Agent 2: Verification   → checks correctness (skill: verification-before-completion)
```

### Design
```
Agent 1: Design         → executes UI/UX task (skill: frontend-design, polish)
Agent 2: Verification   → visual consistency check
```

### Docs / Writing
```
Agent 1: Writer         → produces the content (skill: doc-coauthoring)
Agent 2: Editor         → clarity and polish (skill: distill, clarify)
```

### Marketing
```
Agent 1: Copy/Strategy  → executes marketing task (skill: copywriting, seo-audit)
Agent 2: Review         → checks quality, specs, limits
```

### Cloud / Azure
```
Agent 1: Implementation → deploys/configures (skill: azure-deploy, azure-prepare)
Agent 2: Validation     → verifies it works (skill: azure-validate)
```

### Database
```
Agent 1: Implementation → schema/query/migration (skill: supabase-postgres-best-practices)
Agent 2: Verification   → test correctness
```

### Mobile
```
Agent 1: Implementation → builds feature (skill: building-native-ui, expo-tailwind-setup)
Agent 2: Testing        → device check (skill: webapp-testing)
```

### Video
```
Agent 1: Implementation → builds composition (skill: remotion-best-practices)
Agent 2: Verification   → render and timing check
```

### Game
```
Agent 1: Implementation → builds mechanic/feature (skill: game-design)
Agent 2: QA             → playtest check
```

### Security
```
Agent 1: Audit/Fix      → identifies and fixes issue (skill: harden, audit-website)
Agent 2: Verification   → confirms fix is solid
```

### Testing
```
Agent 1: Test Writer    → writes tests (skill: webapp-testing, playwright-best-practices)
Agent 2: Review         → coverage and edge cases
```

### Content
```
Agent 1: Creation       → produces content (skill: canvas-design, social-content)
Agent 2: Review         → quality, platform specs
```

---

## Step 4 — Context Passing

Each agent receives:
```
TASK: [original user task]
DOMAIN: [domain]
YOUR ROLE: [this agent's specific job]
SKILLS TO USE: [relevant installed skills]
```

For 3-agent runs, Agent 2 also gets Agent 1's output summary.

---

## Step 5 — Agent Failure Handling

If an agent fails:
1. Log: "Agent [name] failed — [reason]"
2. I handle that portion directly
3. Continue and flag in output

---

## Step 6 — Output

Clean, direct result:

```
# LightMaster Result
Task: [task]
Domain: [domain]

## Result
[the actual output — code, copy, plan, etc.]

## Verification Notes
[what was checked, any issues found]

## Flags
[anything needing attention — only if relevant]
```

No lengthy merged report — just the result and what matters.

---

## Skill Update Protocol

When user says **"I added [skill-name]"**:
1. Verify: check `C:/Users/furqa/.agents/skills/[name]` exists
2. Read its skill.md
3. Show: "Found [skill]. Adding to [category] domain. Correct?"
4. Update this file AND super-master — always both together
5. Confirm: "Both masters updated with [skill-name]"

When user says **"Some skills were updated"**:
1. Ask which one(s)
2. Re-read that skill's skill.md
3. Update if behaviour changed
4. Confirm what changed

**Gap detection:** If task seems to need something unmapped, ask:
"Did you recently install something related to [X]?"

---

## Token Budget
- Target: ~5,000–8,000 tokens per run
- Hard cap: 3 agents maximum
- Mixed domain: dominant domain only, 2-3 agents

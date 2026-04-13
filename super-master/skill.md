---
name: super-master
description: Heavy multi-agent orchestrator. Dispatches up to 5 specialized agents in 3 parallel waves for complex tasks. Use for websites, apps, architecture, campaigns, and anything where mistakes are expensive.
---

# SuperMaster — Multi-Agent Orchestrator

## When To Use
- Building full websites, apps, or features
- Architecture and design decisions
- Marketing campaigns from scratch
- Anything user-facing or high-stakes
- Tasks where a mistake costs hours

## When NOT To Use
- Simple bug fixes → talk to me directly
- Quick questions → talk to me directly
- Single-file changes → use `/light-master`

---

## Step 1 — Task Classification

### If task is under 5 words:
Stop. Ask the user for more detail before proceeding.

### If user provided a domain label:
Format: `/super-master [domain]: [task]`
Example: `/super-master design: build a multi-page company website`
→ Skip classification, use the specified domain directly.

### Otherwise — Auto-detect domain from keywords:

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
| Mixed | spans 2 or more domains above |

---

## Step 2 — Show Plan Before Running

Always display this before dispatching agents:

```
Domain detected: [domain] ([auto-detected] or [you specified])
Task: [user's task]
Agent team: [list agents and their roles]
Waves: [number]
Est. tokens: ~[range]k

Proceed? (or correct the domain if wrong)
```

Wait for user confirmation before Wave 1.

---

## Step 3 — Agent Teams Per Domain

**Hard rule: Maximum 5 agents total regardless of domain or mixed mode.**

### Design / Product / Website
```
Wave 1 (parallel):
├── CEO Agent        → business goals, brand, audience, purpose
├── Design Agent     → UI/UX, layout, visual hierarchy (skill: frontend-design, polish)
└── Marketing Agent  → messaging, CTAs, conversion (skill: copywriting, page-cro)

Wave 2 (parallel):
├── Engineer Agent   → tech stack, components, SEO structure (skill: vercel-react-best-practices)
└── Content Agent    → page copy, tone, headings (skill: doc-coauthoring)

Wave 3 (parallel):
├── QA Agent         → consistency, completeness check
└── Review Agent     → final report, flags conflicts
```
*Note: Cap at 5 — merge QA + Review into one agent if needed.*

### Code
```
Wave 1 (parallel):
├── Planner Agent    → approach, architecture, edge cases (skill: writing-plans)
└── TDD Agent        → tests first (skill: test-driven-development)

Wave 2:
└── Implementation Agent → builds the feature

Wave 3 (parallel):
├── Verification Agent   → correctness check (skill: verification-before-completion)
└── Review Agent         → code quality (skill: requesting-code-review)
```

### Marketing
```
Wave 1 (parallel):
├── Strategy Agent   → positioning, angles, audience (skill: marketing-psychology, content-strategy)
└── Copy Agent       → headlines, CTAs, primary text (skill: copywriting, ad-creative)

Wave 2 (parallel):
├── SEO Agent        → keywords, structure (skill: seo-audit, programmatic-seo)
└── CRO Agent        → conversion optimization (skill: page-cro, onboarding-cro)

Wave 3:
└── Review Agent     → final check, consistency
```

### Docs / Writing
```
Wave 1 (parallel):
├── Planner Agent    → structure, outline (skill: writing-plans)
└── Domain Agent     → subject matter expertise

Wave 2:
└── Writer Agent     → full content (skill: doc-coauthoring)

Wave 3 (parallel):
├── Editor Agent     → clarity, tone, polish (skill: distill, clarify)
└── Review Agent     → final check
```

### Cloud / Azure
```
Wave 1 (parallel):
├── Architect Agent  → design, services selection (skill: azure-prepare, microsoft-foundry)
└── Security Agent   → compliance, RBAC (skill: azure-compliance, azure-rbac)

Wave 2 (parallel):
├── Implementation Agent → deployment (skill: azure-deploy)
└── Cost Agent           → optimization (skill: azure-cost-optimization)

Wave 3:
└── Validation Agent → verify everything works (skill: azure-validate, azure-diagnostics)
```

### Database
```
Wave 1 (parallel):
├── Schema Agent     → design, relationships (skill: supabase-postgres-best-practices)
└── Performance Agent → indexes, queries

Wave 2:
└── Implementation Agent → migrations, seed data

Wave 3 (parallel):
├── Verification Agent → test queries, constraints
└── Review Agent       → final check
```

### Mobile
```
Wave 1 (parallel):
├── Platform Agent   → Expo/RN setup, patterns (skill: building-native-ui, expo-tailwind-setup)
└── UI Agent         → mobile-specific design (skill: sleek-design-mobile-apps, mobile-ios-design)

Wave 2 (parallel):
├── Implementation Agent → feature build
└── Data Agent           → fetching, state (skill: native-data-fetching)

Wave 3:
└── Testing Agent    → device testing (skill: webapp-testing)
```

### Video
```
Wave 1 (parallel):
├── Planner Agent    → storyboard, scenes, flow
└── Remotion Agent   → composition setup (skill: remotion-best-practices)

Wave 2:
└── Implementation Agent → build compositions, animations

Wave 3:
└── Verification Agent → render check, timing review
```

### Game
```
Wave 1 (parallel):
├── Design Agent     → mechanics, player experience (skill: game-design)
└── Planner Agent    → systems, architecture

Wave 2:
└── Implementation Agent → build core loop

Wave 3 (parallel):
├── QA Agent         → playtest, balance check
└── Review Agent     → final polish
```

### Security
```
Wave 1 (parallel):
├── Audit Agent      → vulnerability scan, OWASP review (skill: audit-website, harden)
└── Compliance Agent → policy, standards check

Wave 2:
└── Implementation Agent → apply fixes

Wave 3:
└── Verification Agent → re-audit, confirm fixes
```

### Testing
```
Wave 1 (parallel):
├── Planner Agent    → test strategy, coverage plan
└── TDD Agent        → test-first approach (skill: test-driven-development)

Wave 2:
└── Test Writer Agent → full test suite (skill: webapp-testing, playwright-best-practices)

Wave 3:
└── Review Agent     → coverage check, edge cases
```

### Content
```
Wave 1 (parallel):
├── Strategy Agent   → platform, audience, format (skill: content-strategy, social-content)
└── Creative Agent   → visual concepts (skill: canvas-design, algorithmic-art)

Wave 2 (parallel):
├── Production Agent → create assets
└── Copy Agent       → captions, descriptions (skill: copywriting)

Wave 3:
└── Review Agent     → consistency, platform specs
```

### Mixed Domain
- Detect all domains present
- Show user: "Detected: [Domain A] + [Domain B]"
- Allocate 5 agent slots across both domains by relevance
- Always include CEO Agent in Wave 1 for any user-facing mixed task

---

## Step 4 — Context Passing Between Waves

Each wave receives a structured brief containing:
```
TASK: [original user task]
DOMAIN: [detected/specified domain]
PREVIOUS WAVE OUTPUT: [summary of what prior agents decided/produced]
YOUR ROLE: [this agent's specific job]
SKILLS TO USE: [relevant installed skills]
```

This ensures no agent works blind.

---

## Step 5 — Agent Failure Handling

If any agent fails:
1. Log: "Agent [name] failed — [reason]"
2. Skip that agent
3. Orchestrator handles that portion directly OR assigns a spare agent
4. Continue the chain
5. Flag the failure clearly in the final report

---

## Step 6 — Final Output

Deliver a **full merged report** containing:

```
# SuperMaster Report
Task: [task]
Domain: [domain]
Agents used: [list]

## [Agent 1 Name] Output
[their findings/output]

## [Agent 2 Name] Output
[their findings/output]

[...all agents...]

## Final Summary
[merged conclusions, key decisions, what was built/planned]

## Flags & Issues
[anything that failed, conflicts between agents, items needing user attention]
```

---

## Skill Update Protocol

When user says **"I added [skill-name]"**:
1. Verify: check `C:/Users/furqa/.agents/skills/[name]` exists
2. Read its skill.md to understand what it does
3. Show user: "Found [skill]. Adding to [category] domain. Correct?"
4. Update this file (super-master) AND light-master — always both together
5. Confirm: "Both masters updated with [skill-name]"

When user says **"Some skills were updated"**:
1. Ask: "Which skill(s) were updated?"
2. Re-read that skill's skill.md
3. Update domain mapping if behaviour changed
4. Confirm what changed

**Gap detection:** If a task seems to need something not in the current map, ask:
"This task might benefit from a skill I don't have mapped — did you recently install something related to [X]?"

---

## Token Budget
- Target: ~18,000–25,000 tokens per run
- Hard cap: 5 agents maximum
- Mixed domain: 5 agents shared across domains, not per domain

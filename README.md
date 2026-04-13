# My Skills

Custom Claude Code skills for multi-agent task orchestration.

## Skills

### `/super-master` — Heavy Orchestrator
Dispatches up to 5 specialized agents in 3 parallel waves. Use for complex tasks: full websites, apps, architecture, campaigns, anything high-stakes.

**Token cost:** ~18k–25k  
**Agents:** Max 5  

```bash
npx skills add Atif-Furqaan/my-skills@super-master -g -y
```

### `/light-master` — Lean Executor
Dispatches 2–3 agents for medium tasks. Use when you know what you want but want proper execution and verification.

**Token cost:** ~5k–8k  
**Agents:** Max 3  

```bash
npx skills add Atif-Furqaan/my-skills@light-master -g -y
```

## Usage

```
/super-master build me a multi-page company website
/super-master design: build me a login page
/light-master fix the header component styling
/light-master marketing: write 5 email subject lines
```

## Reinstall on New Machine

```bash
npx skills add Atif-Furqaan/my-skills@super-master -g -y
npx skills add Atif-Furqaan/my-skills@light-master -g -y
```

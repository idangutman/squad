# Long-Term Memory: Integration Guide

> **Purpose:** Concrete changes to `squad.agent.md`, templates, and agent workflows to add hierarchical long-term memory to Squad.

---

## 1. New Templates

### 1.1 Agent Memory Template

Create `.squad/templates/memory.md`:

```markdown
# {Name} — Memory

> Last updated: {date}

## Project Context

- **Project:** {project name}
- **Stack:** {languages, frameworks, tools}
- **Repo:** {repository name}
- **User:** {primary user name}

## Quick Reference

| What | Path |
|------|------|
| (populate as you learn the project) | — |

## Architecture Overview

(High-level understanding of the system — populate after first deep work session)

## Cross-Cutting Patterns

(Reusable patterns you discover — populate as you work)

## Topic Index

| Topic | File | Key Contents |
|-------|------|-------------|
| (none yet) | — | — |

## Key Decisions

(Decisions you made or need to remember — not duplicating decisions.md,
but your domain-specific interpretation)

## User Preferences

(How the user likes things done in your domain)
```

### 1.2 Coordinator Memory Template

Create `.squad/templates/coordinator-memory.md`:

```markdown
# Coordinator — Memory

> Last updated: {date}

## User: {user name}

## Workflow Preferences

(Learned workflows and patterns for this project)

## Topic Index

| Topic | File | Key Contents |
|-------|------|-------------|
| (none yet) | — | — |

## Key Directives

(Important rules distilled from decisions — the ones that affect
routing, coordination, and agent spawning)

## Project Quick Reference

(Repo layout, worktree structure, branch conventions, key paths)
```

---

## 2. Charter Template Changes

Add a `## Memory` section to `.squad/templates/charter.md`, after the `## Collaboration` section:

```markdown
## Memory

Your memory lives in `.squad/agents/{name}/memory.md` — read it before starting work.

- **memory.md** (≤10KB) is your index. It links to topic files for details.
- **memory-{topic}.md** (≤20KB each) hold detailed knowledge.
  Load only what's needed for the current task.
- **You own your memory.** Update it after significant work — add key paths,
  patterns, decisions, user preferences.
- **Keep it compact.** When memory.md approaches 10KB, reorganize: move details
  into topic files, keep the index lean.
- **history.md** remains your session log with progressive summarization.
  Read it for recent session context and task continuity.
```

---

## 3. Spawn Prompt Changes

### 3.1 Pre-Work Reads

In the standard agent spawn template, change the pre-work read instructions from:

```
Read .squad/agents/{name}/history.md (your project knowledge).
Read .squad/decisions.md (team decisions to respect).
```

To:

```
Read .squad/agents/{name}/memory.md (your structured project knowledge — ALWAYS read this).
Read .squad/agents/{name}/history.md (your session log — read for continuity and recent context).
Read .squad/decisions.md (team decisions to respect).
```

### 3.2 Post-Work Updates

In the `AFTER work:` block of the spawn template, add a memory update step between the history append and the decisions write:

```
AFTER work:
1. APPEND to .squad/agents/{name}/history.md under "## Learnings":
   architecture decisions, patterns, user preferences, key file paths.
2. If you learned something lasting about the project, UPDATE
   .squad/agents/{name}/memory.md (or the relevant memory-{topic}.md).
   Keep the index ≤10KB and topic files ≤20KB.
3. If you made a team-relevant decision, write to:
   .squad/decisions/inbox/{name}-{brief-slug}.md
```

### 3.3 Lightweight Spawn Template

The lightweight spawn template (used for small, focused tasks) does NOT read memory or history — this is by design. No changes needed.

---

## 4. Source of Truth Table

Add these rows to the Source of Truth Hierarchy table in `squad.agent.md`:

```markdown
| `.squad/memory.md` | **Coordinator operational memory.** Workflow patterns, routing preferences, project reference. | Squad (Coordinator) | Squad (Coordinator) |
| `.squad/agents/{name}/memory.md` | **Agent project knowledge.** Hierarchical, indexed, curated. | Owning agent only | Owning agent, Scribe (read-only) |
| `.squad/agents/{name}/memory-{topic}.md` | **Agent deep knowledge.** Topic-specific details, loaded on demand. | Owning agent only | Owning agent, Scribe (read-only) |
```

---

## 5. .gitattributes Addition

Add memory files to the merge-safe list in the `.gitattributes` template:

```
.squad/memory.md merge=union
.squad/agents/*/memory.md merge=union
.squad/agents/*/memory-*.md merge=union
```

---

## 6. Init Mode Changes

### 6.1 Phase 2 (Create the Team)

After creating each agent's `charter.md` and `history.md`, also:

1. Create `memory.md` for the agent from the memory template, seeded with project context from `team.md`.
2. Ensure the agent's charter includes the `## Memory` section.

After creating all agents:

1. Create `.squad/memory.md` (coordinator memory) from the coordinator memory template.
2. Seed with user name and project context.

### 6.2 Adding Team Members

When adding a new member to an existing squad:

1. Create `memory.md` from the memory template, seeded with project context from `team.md`.
2. Include the `## Memory` section in the new agent's charter.

---

## 7. Coordinator Memory Behavior

### 7.1 Session Start

On every session start (after resolving team root), if `.squad/memory.md` exists, read it. This gives the coordinator persistent knowledge across sessions.

### 7.2 Routing: "Remember" / "Forget" / "Load Memory"

Add these to the coordinator's routing table:

| Signal | Action |
|--------|--------|
| "remember that..." / "{AgentName}, remember that..." | See Remember flow below |
| "forget that..." / "{AgentName}, forget that..." | See Forget flow below |
| "load memory" / "{AgentName}, load memory" | Re-read memory files for the named agent or coordinator |

**Remember flow:**

1. **If addressed to a specific agent:** Spawn that agent with the instruction to add the item to its memory. The agent decides WHERE in its memory hierarchy it belongs.
2. **If addressed to the team / unaddressed:** The coordinator adds it to its own memory under Key Directives.
3. **If it's a team-wide directive:** Additionally capture to decisions inbox (existing directive capture behavior).

**Forget flow:**

1. **If addressed to a specific agent:** Spawn that agent with the instruction to remove or update the item in its memory.
2. **If addressed to the coordinator:** Coordinator removes it from its own memory.
3. **If it contradicts a directive:** Also remove the directive from decisions.md (Scribe handles this).

---

## 8. Ownership Enforcement

### 8.1 Coordinator Rule

Add to the coordinator's constraints section:

```
NEVER update agent memory files directly. Always spawn the owning
agent and have them update their own memory. This prevents context
bleed between domains.
```

### 8.2 Access Control Table

| Actor | May Read Memory | May Write Memory |
|-------|-----------------|------------------|
| Owning agent | ✅ Own memory.md + topic files | ✅ Own memory.md + topic files |
| Other agents | ❌ | ❌ |
| Coordinator | ❌ Agent memory | ❌ Agent memory |
| Scribe | ✅ Read-only (for state preservation) | ❌ |
| User (via coordinator) | ✅ Can request reads | ✅ Via agent spawn (see Remember/Forget) |

### 8.3 Scribe Charter Update

Add to the Scribe's charter:

```markdown
## Memory Access

You may READ agent memory files (memory.md, memory-{topic}.md) for
state preservation purposes — e.g., including memory state in session
logs or orchestration entries. You may NOT write to agent memory files.
Memory is owned exclusively by each agent.
```

---

## 9. Memory Maintenance

### 9.1 Agent Self-Maintenance

Agents correct stale information in their memory during normal work. No coordinator intervention needed. Add to the charter `## Memory` section:

```
If you discover something in your memory is outdated during work,
correct it immediately. Note: `> Updated {date}: {what changed}`
```

### 9.2 Size-Based Maintenance

Add size checks to the agent's post-work routine. These align with the existing progressive summarization thresholds:

| File | Limit | Action |
|------|-------|--------|
| `memory.md` | 10KB | Move detailed sections to topic files. Keep the index lean. |
| `memory-{topic}.md` | 20KB | Split into sub-topics. Update the topic index. |
| `history.md` | ~12KB | Progressive summarization (existing — no change) |

### 9.3 Coordinator-Triggered Maintenance

The coordinator can instruct an agent to review its memory:

```
"{AgentName}, review your memory — the codebase has changed
significantly since your last update."
```

This spawns the agent with an explicit memory-review task.

---

## 10. Migration Path (Existing Squads)

For repos that already have Squad configured:

1. **Non-breaking.** Memory is additive — existing history.md and progressive summarization continue unchanged.
2. **Opt-in per agent.** Add the `## Memory` section to an agent's charter and create its `memory.md`. The agent starts using memory on next spawn.
3. **Bootstrap from history.** When an agent first gets memory, it can read its existing history.md (including compressed summaries) and extract lasting knowledge into memory.md. This is a one-time operation.
4. **Coordinator memory.** Create `.squad/memory.md` when ready. The coordinator starts using it immediately.

No agents break if memory files don't exist — agents gracefully handle missing files (they just skip the read, same as missing history.md).

---

## Summary of Changes

| Component | Change | Complexity |
|-----------|--------|-----------|
| `templates/memory.md` | New file (agent memory template) | Small |
| `templates/coordinator-memory.md` | New file (coordinator memory template) | Small |
| `templates/charter.md` | Add `## Memory` section | Trivial |
| Init Mode Phase 2 | Create memory.md for agents + coordinator | Small |
| Add Team Member flow | Create memory.md for new agent | Small |
| Spawn prompt template | Add memory.md read alongside history.md, add post-work memory update | Small |
| Source of Truth table | Add memory file entries with Scribe read-only access | Trivial |
| `.gitattributes` template | Add memory files to merge-safe list | Trivial |
| Coordinator routing | Handle "remember"/"forget"/"load memory" intents | Medium |
| Coordinator session start | Read `.squad/memory.md` if present | Small |
| Scribe charter | Add read-only memory access for state preservation | Trivial |
| Ownership enforcement | Add coordinator constraint + access control table | Small |
| Documentation | Update memory system docs to describe hierarchical layer | Medium |

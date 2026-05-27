# RFC: Hierarchical Long-Term Memory for Squad Agents

> **Status:** Proposal  
> **Author:** Idan Gutman  
> **Date:** 2026-05-11  
> **Tested in:** Production Squad deployment (6 agents, ~4 months of active use)  
> **Companion doc:** [`long-term-memory-install.md`](long-term-memory-install.md) — integration guide for squad.agent.md

## Problem

Squad's existing memory system has two layers: personal history (`history.md` with progressive summarization) and shared decisions (`decisions.md`). This works well for short-lived projects, but breaks down as projects grow in complexity and session count:

1. **history.md is chronological, not structural.** Even with progressive summarization, history.md is a compressed timeline — it tells you *what happened*, not *how the system works*. An agent that spent 10 sessions learning a codebase's architecture has that knowledge scattered across summarized session entries. There's no structured way to retrieve "what are the core interfaces?" or "how does the DI registration work?" without reading the entire file and mentally reconstructing the picture.

2. **No hierarchical loading.** Everything loads into context at once. An agent working on a small bug fix loads the same context as one doing a major architectural refactor. There's no way to say "load the overview, then drill into detection engines only if the task needs it."

3. **Coordinator has no memory.** The coordinator re-discovers user preferences, workflow patterns, and project layout every session. Directives help, but they're scattered in decisions.md — not organized operational knowledge. The coordinator can't remember "the workflow for deploying to staging" or "the user prefers X model for agent Y."

4. **No ownership boundaries on knowledge.** Any agent can theoretically read or write any file. There's no mechanism to say "this knowledge belongs to this agent" — which matters because agents have domain-specific mental models that shouldn't bleed across roles. A backend developer's understanding of the codebase is structured differently from a tester's.

### What This Proposal Does NOT Do

- **Does NOT replace history.md.** History remains the session log with progressive summarization. Agents continue to read it — especially the compressed summaries, which provide valuable continuity for task continuation.
- **Does NOT replace decisions.md.** Shared decisions remain the team's canonical brain.
- **Does NOT change the Scribe.** Scribe's job (merge decisions, write logs, summarize history) is unchanged — with one addition: Scribe may now READ memory files for state preservation.

## Solution: Hierarchical Agent Memory

Add a structured memory layer alongside the existing history.md system. Memory is curated knowledge; history is session context. Both are read at spawn time.

### Architecture

```
.squad/
├── memory.md                          # Coordinator memory (index)
├── memory-{topic}.md                  # Coordinator topic files (on demand)
├── agents/
│   ├── {name}/
│   │   ├── charter.md                 # Identity (unchanged)
│   │   ├── history.md                 # Session log with progressive summarization (unchanged)
│   │   ├── memory.md                  # Agent memory index (NEW)
│   │   └── memory-{topic}.md          # Agent topic files (NEW, on demand)
```

### How Memory and History Work Together

| File | Purpose | When Read | Content Style |
|------|---------|-----------|---------------|
| `memory.md` | Structured project knowledge | Always at spawn | Curated, organized by topic, updated in-place |
| `memory-{topic}.md` | Deep dives on specific subjects | On demand, when task needs it | Detailed reference, code snippets, diagrams |
| `history.md` | Session continuity + learnings | Always at spawn | Chronological, progressively summarized |
| `decisions.md` | Team policies and standards | Always at spawn | Shared, append-only |

**Key insight:** Memory answers "how does this system work?" History answers "what did we do recently?" Both are valuable. Memory gives the agent instant structural understanding; history gives it continuity across sessions.

### Two-Tier Memory Structure

#### Tier 1: Index (`memory.md`, ≤10KB)

The index is the agent's "table of contents." Always loaded at spawn. Contains:

- **Quick Reference** — key file paths, build commands, tool configurations
- **Architecture Overview** — high-level system understanding (diagrams, data flow)
- **Core Interfaces** — the abstractions this agent works with most
- **Topic Index** — table linking to tier-2 topic files with brief descriptions
- **Cross-Cutting Patterns** — patterns that apply across multiple topics
- **Key Decisions** — important decisions this agent made or needs to remember
- **User Preferences** — how the user likes things done in this agent's domain

**Design principle:** The index should give the agent enough context to understand the project and decide which topic files to load. It should NOT contain deep implementation details — those go in topic files.

#### Tier 2: Topic Files (`memory-{topic}.md`, ≤20KB each)

Topic files contain deep knowledge on specific subjects. They are loaded **on demand** — only when the current task requires that knowledge. Examples from production:

| Agent | Topic File | Contents |
|-------|-----------|----------|
| Backend Dev | `memory-detection-engines.md` | OneCyber, KQL, BasicFirstSeen engine internals, DI registration |
| Backend Dev | `memory-feeds-pipeline.md` | All 21 feed factories, orchestrator, exporter sinks |
| Backend Dev | `memory-alerts-content.md` | Alert pipeline stages, content structure, enrichment |
| Backend Dev | `memory-service-di.md` | Bootstrap flow, DI registration, config, health checks |
| Platform Eng | `memory-keel.md` | Keel deployment: 19 scenarios, CUE blueprints, multi-cloud topology |
| Platform Eng | `memory-configgen.md` | Ev2 topology generator, porting workflow, resource creators |
| Data Analyst | `memory-kusto-queries.md` | Pre-validated KQL query catalog for investigations |

### Coordinator Memory

The coordinator gets its own memory at `.squad/memory.md`. This stores operational knowledge that the coordinator needs across sessions:

- **User identity and preferences** — who the coordinator works with, how they like to work
- **Workflow patterns** — learned sequences for specific tasks (e.g., "when user says X, the workflow is Y")
- **Key directives** — important rules distilled from decisions.md that affect routing and coordination
- **Project quick reference** — worktree layout, repo structure, branch conventions
- **Topic index** — links to coordinator topic files for deep operational knowledge

**Example coordinator memory entries (from production):**

```markdown
## Workflow Preferences

- Memory system: agents read `memory.md` at spawn alongside history.md.
  Keywords "remember" / "load memory" trigger re-reads.
- Squad state lives in a dedicated worktree — never pollute main repo.

## Key Directives

- NEVER update agent memory files directly. Always spawn the owning
  agent and have them update their own memory. This prevents context
  bleed between domains.
- Trinity always uses `claude-opus-4.6` model (charter preference).
```

## Ownership & Access Control

### Rule: Agents Own Their Memory

Each agent's memory files (`memory.md`, `memory-{topic}.md`) belong exclusively to that agent. This is enforced through convention and coordinator behavior, not filesystem permissions.

| Actor | May Read | May Write |
|-------|----------|-----------|
| Owning agent | ✅ Own memory.md + topic files | ✅ Own memory.md + topic files |
| Other agents | ❌ Other agents' memory | ❌ Other agents' memory |
| Coordinator | ❌ Agent memory files | ❌ Agent memory files |
| Scribe | ✅ Agent memory (read-only, for state preservation) | ❌ Agent memory |
| User (via coordinator) | ✅ Can request reads | ✅ Can request updates (see Human Override) |

### Why Ownership Matters

Agent memory contains domain-specific mental models. If the coordinator or another agent writes to an agent's memory, it can:

1. **Introduce inconsistencies** — the writing agent doesn't have the same mental model
2. **Corrupt the hierarchy** — topic file links may break, size limits may be exceeded
3. **Violate domain boundaries** — mixing concerns across agent specializations

### Coordinator Enforcement

The coordinator MUST follow this rule:

```
NEVER update agent memory files directly. Always spawn the owning
agent and have them update their own memory. This prevents context
bleed between domains.
```

When the user says "remember that Trinity should always use batch mode," the coordinator spawns Trinity with the instruction to update its own memory — it does NOT write to Trinity's memory.md directly.

### Coordinator's Own Memory

The coordinator's memory (`.squad/memory.md`) follows the same ownership principle — the coordinator reads and writes it. Since the coordinator runs inline (not as a spawned agent), the update happens directly during the coordinator's turn.

## Memory Lifecycle

### Creation (Init Mode / Adding Members)

When a new agent is created (Init Mode Phase 2 or Add Team Member flow):

1. Create `memory.md` from the memory template, seeded with project context from `team.md`
2. Add the `## Memory` section to the agent's `charter.md`

When the squad itself is initialized:

1. Create `.squad/memory.md` (coordinator memory) from the coordinator memory template
2. Seed with user name and project context

### Loading (Every Spawn)

At spawn time, the agent reads in this order:

1. **memory.md** — always (structured project knowledge)
2. **history.md** — always (session continuity, compressed summaries, recent learnings)
3. **Topic files** — on demand (scan Topic Index, load only what's relevant to the task)
4. **decisions.md** — always (unchanged from current behavior)

### Updating (After Significant Work)

Agents update their memory after work that produces lasting knowledge. Not every session requires a memory update — only sessions where the agent learned something new about the project, discovered a pattern, or received a user preference.

**Update triggers:**

| Trigger | Action |
|---------|--------|
| Learned project architecture or structure | Add to Quick Reference or Architecture Overview |
| Discovered a reusable pattern | Add to Cross-Cutting Patterns or create topic file |
| User expressed a preference in this domain | Add to User Preferences |
| Made a significant decision | Add to Key Decisions |
| Explored a new subsystem in depth | Create a new topic file, add to Topic Index |
| Memory index approaching 10KB | Reorganize: move details to topic files, keep index lean |

**Update rules:**

1. **Update memory AFTER completing the task** — not during. Memory updates are a post-work step.
2. **Be selective.** Not everything learned is worth remembering. Ask: "Will this help me in a future session?"
3. **Prefer structured formats.** Tables, code blocks, and diagrams are more useful than prose.
4. **Maintain the topic index.** Every topic file must have an entry in the index.
5. **Respect size limits.** Index ≤10KB. Topic files ≤20KB each. If a topic file grows beyond 20KB, split it.

### Maintenance (Keeping Memory Current)

Memory must stay accurate. Stale memory is worse than no memory.

**Self-maintenance (by the owning agent):**

During work, if an agent discovers that something in its memory is outdated (a file path changed, an interface was refactored, a pattern no longer applies):

1. Correct it immediately in the relevant memory file
2. Note the correction: `> Updated {date}: {what changed and why}`

**Coordinator-triggered maintenance:**

The coordinator can instruct an agent to review and update its memory:

- `"{AgentName}, review your memory — the codebase has changed significantly since your last update."`
- This spawns the agent with an explicit memory-review task

**Size-based maintenance:**

| File | Limit | Action When Exceeded |
|------|-------|---------------------|
| `memory.md` | 10KB | Move detailed sections to topic files. Keep the index lean. |
| `memory-{topic}.md` | 20KB | Split into sub-topics. Update the topic index. |
| `history.md` | ~12KB | Progressive summarization (existing Squad behavior via Scribe) |

### Archival

When an agent is retired (moved to `_alumni/`), its memory files move with it. This preserves institutional knowledge that may be useful if the role is re-staffed.

## Human Override: Remember and Forget

Users can explicitly control what agents remember or forget.

### "Remember This"

When the user says "remember that..." or "{AgentName}, remember that...":

1. **If addressed to a specific agent:** Spawn that agent with the instruction to add the item to its memory. The agent decides WHERE in its memory hierarchy the item belongs.
2. **If addressed to the team / unaddressed:** The coordinator adds it to its own memory under Key Directives.
3. **If it's a team-wide directive:** Additionally capture to decisions inbox (existing directive capture behavior).

**Examples:**
- *"Trinity, remember that the AI feed uses batch mode, not single."* → Coordinator spawns Trinity to update her memory.
- *"Remember that we always use kebab-case for branch names."* → Coordinator adds to its own memory AND captures as directive.

### "Forget This"

When the user says "forget that..." or "{AgentName}, forget that...":

1. **If addressed to a specific agent:** Spawn that agent with the instruction to remove or update the item in its memory.
2. **If addressed to the coordinator:** Coordinator removes it from its own memory.
3. **If it contradicts a directive:** Also remove the directive from decisions.md (Scribe handles this).

**Examples:**
- *"Morpheus, forget the old Keel deployment structure — we migrated."* → Coordinator spawns Morpheus to update his memory.
- *"Forget the rule about using YAML for configs."* → Coordinator removes from its memory, Scribe removes from decisions.md.

### "Load Memory" / "Refresh Memory"

When the user says "load memory" or "{AgentName}, load memory":

- Triggers a re-read of the agent's memory files during the current session.
- Useful when memory was updated externally (e.g., manually edited by the user).

## Design Decisions & Rationale

### Why Not Just Improve history.md?

history.md with progressive summarization is a good session log. But a compressed timeline still answers "what happened?" — not "how does the system work?" Memory is curated, organized by topic, and updated in-place. These are fundamentally different content management strategies. Both are needed.

### Why Size Limits?

Context windows are finite and expensive. An agent that loads 50KB of memory before starting work has less room for the actual task. The 10KB index / 20KB topic file limits are based on production experience — they provide enough room for comprehensive knowledge while staying within ~5-10% of a typical context window.

### Why Not a Database?

Markdown files are:
- Readable by humans (for debugging and manual editing)
- Versionable in git (with merge drivers)
- Editable by agents using the same tools they use for code
- Portable across all Copilot surfaces (CLI, VS Code, GitHub.com)

SQL is CLI-only (see Client Compatibility in squad.agent.md). A database-backed memory would break on VS Code and other surfaces.

### Why Ownership Instead of Shared Memory?

Shared memory creates coordination problems:
- **Write conflicts** — two agents updating the same memory file
- **Mental model corruption** — a tester's view of the codebase is structured differently than a developer's
- **Accountability** — if anyone can write, no one is responsible for accuracy

The drop-box pattern (used for decisions) could theoretically work, but memory isn't decisions — it's structured knowledge that requires the owning agent's domain expertise to organize correctly.

### Why Separate Coordinator Memory?

The coordinator has different knowledge needs than agents. It needs to remember:
- User interaction patterns (not code patterns)
- Workflow sequences (not implementation details)
- Routing preferences (not domain knowledge)

Mixing coordinator memory with agent memory would violate the same ownership principles that protect agent memory.

## Migration Path (Existing Squads)

For repos that already have Squad configured:

1. **Non-breaking.** Memory is additive — existing history.md continues to work unchanged.
2. **Opt-in per agent.** Add the `## Memory` section to an agent's charter and create its `memory.md`. The agent starts using memory on next spawn.
3. **Bootstrap from history.** When an agent first gets memory, it can read its existing history.md and extract lasting knowledge into memory.md. This is a one-time operation.
4. **Coordinator memory.** Create `.squad/memory.md` when ready. The coordinator starts using it immediately.

No agents break if memory files don't exist — the spawn prompt says "read memory.md" but agents gracefully handle missing files (they just skip it, same as missing history.md).

## Production Evidence

This system has been running in production for ~4 months across a 6-agent squad on a complex .NET codebase (~100K lines). Results:

- **Trinity** (Backend Dev) accumulated 4 topic files covering detection engines, feeds/pipeline, alerts/content, and service/DI. Her memory index is ~4KB with a comprehensive architecture overview and interface table that lets her navigate the codebase immediately on spawn.

- **Morpheus** (Platform Engineer) accumulated 2 topic files covering Keel deployment and Ev2/ConfigurationGeneration. His memory includes critical workflow rules learned from past mistakes (a failed port that taught the "copy-then-modify" pattern).

- **Niobe** (Data Analyst) accumulated 1 topic file with a pre-validated Kusto query catalog. Instead of writing queries from scratch each session, she loads proven queries from memory.

- **Coordinator** memory includes worktree layout, agent model preferences, and project-specific workflow patterns. These are things that were re-discovered every session before memory was introduced.

The hierarchical loading is the key win: an agent working on a small fix loads ~4KB (index only). An agent doing a major refactor loads ~4KB (index) + ~15KB (relevant topic file) = ~19KB. Without hierarchy, every spawn would load the full ~50KB+.

## Summary of Changes Required

| Component | Change | Complexity |
|-----------|--------|-----------|
| `templates/charter.md` | Add `## Memory` section | Trivial |
| `templates/memory.md` | New file (agent memory template) | Small |
| `templates/coordinator-memory.md` | New file (coordinator memory template) | Small |
| Init Mode Phase 2 | Create memory.md for agents + coordinator | Small |
| Add Team Member flow | Create memory.md for new agent | Small |
| Spawn prompt template | Add memory.md read alongside history.md, add post-work memory update | Small |
| Source of Truth table | Add memory file entries | Trivial |
| `.gitattributes` template | Add memory files to merge-safe list | Trivial |
| Coordinator routing | Handle "remember"/"forget"/"load memory" intents | Medium |
| Coordinator memory | Read/write `.squad/memory.md` on session start | Medium |
| Directive capture | Route "remember" to agent spawn or coordinator memory | Medium |
| Scribe charter | Add read-only memory access for state preservation | Trivial |
| Documentation | Update squad.agent.md with memory sections | Medium |

No breaking changes to: history.md, progressive summarization, decisions system, orchestration logging, casting, ceremonies, Ralph, GitHub Issues Mode, PRD Mode, or any existing agent behavior. Memory is purely additive.

See [`long-term-memory-install.md`](long-term-memory-install.md) for the concrete integration instructions.

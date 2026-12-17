# ManifestGenerator

A coding-agent skill that turns a free-form project description into two files that stay apart:

- `PROJECT_MANIFEST.md` — the project alone: what it is, who uses it, its stack, domain, conventions, constraints and standards. It names no part of any factory.
- `SOFTWARE_FACTORY_MANIFEST.md` — the software factory alone: its agents, formulas, orders, gates and packs as they are, and the general capabilities it needs to build projects of this kind. It names no project.

Works in Claude Code, Codex CLI, Gemini CLI, or any agent runtime that can execute
markdown-based skill instructions.

---

## Files

The skill is the `manifest-generator/` folder, and an install copies all three of its files:

| File | Contents |
|------|----------|
| `manifest-generator/SKILL.md` | The procedure: phases, questions, the separation rule and the checks |
| `manifest-generator/PROJECT_MANIFEST.template.md` | The structure of `PROJECT_MANIFEST.md`, 11 sections |
| `manifest-generator/SOFTWARE_FACTORY_MANIFEST.template.md` | The structure of `SOFTWARE_FACTORY_MANIFEST.md`, 7 sections |

`examples/fired-up-pizza/` holds a worked example: an input description and both manifests generated from it.

---

## Install

**Recommended — works with 45+ agent runtimes (Claude Code, Cursor, Codex, Gemini CLI, and more):**

```bash
npx skills add actual-software/manifest-generator
```

The `skills` CLI will prompt you to choose which agent runtimes to install into.
Add `--yes` to skip prompts and install to all universal targets:

```bash
npx skills add actual-software/manifest-generator --yes
```

**Manual install — git clone, then copy the skill folder:**

```bash
git clone --depth 1 https://github.com/actual-software/manifest-generator.git /tmp/manifest-generator

# Global (all projects)
mkdir -p ~/.claude/skills && cp -R /tmp/manifest-generator/manifest-generator ~/.claude/skills/

# Project-local (this project only)
mkdir -p .claude/skills && cp -R /tmp/manifest-generator/manifest-generator .claude/skills/
```

Then invoke with `/manifest-generator` in Claude Code, or the equivalent slash
command in your agent runtime.

**Update:** run the `npx skills add` line again, or pull the clone and copy the folder again.

---

## Usage

```
/manifest-generator [path to a project description] [where your factory is]
```

The skill will:
1. Accept your project description (paste it, or provide a file path)
2. Extract structured content against the 11 project manifest sections
3. Ask questions only for what it couldn't extract (none if your description is rich)
4. Write `PROJECT_MANIFEST.md`, which names no factory component
5. Find your factory and read its components: for a Gas City city, with read-only `gc` commands (`gc agent list`, `gc formula list`, `gc order list` and their `show` forms) or from its `city.toml`, `pack.toml` and folders; for anything else, from its configuration files
6. Ask only about what the factory's files can't say, such as approvals kept by habit and what must never be automated
7. Work out the capabilities projects of this kind need, and which components cover them
8. Write `SOFTWARE_FACTORY_MANIFEST.md`, which names no project

With no factory yet, answer "none" when it asks where yours is: the factory manifest then proposes components for every capability, each labeled `(proposed)`.

Both files are written to the current directory. The factory manifest describes the factory, so keep it with the factory's files.

**Resume:** If `PROJECT_MANIFEST.md` already exists but `SOFTWARE_FACTORY_MANIFEST.md`
doesn't, re-invoking the skill skips to the factory manifest.

---

## Factory Components

The factory manifest is written from the factory you have, with no fixed number of agents or steps. It reads these kinds of component:

| Kind | Description |
|------|-------------|
| Agent | A role that does work: plans, codes, reviews, merges, coordinates |
| Formula | A workflow: ordered steps, each routed to an agent, with checks and retries |
| Order | A trigger that starts work on a schedule, an event or a condition |
| Gate | A point where work waits for a person's approval, an automated check or an event |
| Pack | A bundle of agents, formulas, orders and scripts the factory imports |
| Other | Skills, MCP servers, commands, and the rigs (repositories) the factory works in |

Built for [Gas City](https://github.com/gastownhall/gascity) and usable with any
multi-agent factory whose components can be read from files or described.

---

## Example

See `examples/fired-up-pizza/` for a complete worked example:
- `PROJECT_OVERVIEW.md` — the input description
- `PROJECT_MANIFEST.md` — the generated project manifest
- `SOFTWARE_FACTORY_MANIFEST.md` — the generated factory manifest, for an example Gas City city with four agents, two formulas, one order and four gates

To try it yourself:

```bash
cd /tmp/test-manifest-generator
/manifest-generator examples/fired-up-pizza/PROJECT_OVERVIEW.md
```

---

## Manual Smoke Tests

Run these before submitting a new version or after modifying the skill.

### Test 1: Golden path (rich description, a real factory)

**Input:** The Fired Up Pizza description from `examples/fired-up-pizza/PROJECT_OVERVIEW.md`, run from a folder outside a Gas City city, naming the city's folder when the skill asks.

**Expected:**
- ≤ 3 questions asked before `PROJECT_MANIFEST.md` is written
- All 11 sections of `PROJECT_MANIFEST.md` are filled with non-placeholder content
- `SOFTWARE_FACTORY_MANIFEST.md` has all 7 sections
- Its Components table lists the city's agents, formulas, orders and gates with the command or file each came from, and no others unless labeled `(proposed)`
- Every capability in Required Capabilities has a status: covered, partial or gap

### Test 2: Thin description (one-liner)

**Input:** `"A pizza ordering app"`

**Expected:**
- Exactly 5 gap-fill questions asked (one for each always-ask section: Overview, Tech Stack, Domain Model, Constraints, Success Criteria)
- After answering all 5, both files are written and complete

### Test 3: Resume detection

**Setup:** Write a stub `PROJECT_MANIFEST.md` to a test directory (copy the Fired Up Pizza one). Ensure `SOFTWARE_FACTORY_MANIFEST.md` does NOT exist.

**Input:** Invoke `/manifest-generator` with no description.

**Expected:**
- Phases 1–5 are skipped
- Agent says "Found existing PROJECT_MANIFEST.md — skipping to the factory manifest"
- Only `SOFTWARE_FACTORY_MANIFEST.md` is written

### Test 4: Text-mode fallback (Codex CLI / Gemini CLI)

**Input:** Run in a runtime without AskUserQuestion (Codex CLI with a thin description).

**Expected:**
- Gap-fill questions printed as a numbered list in a single response
- User provides all answers in one message
- Both files written correctly

### Test 5: Overwrite guard

**Setup:** Both `PROJECT_MANIFEST.md` and `SOFTWARE_FACTORY_MANIFEST.md` already exist.

**Input:** Invoke `/manifest-generator` with the Fired Up Pizza description.

**Expected:**
- User is asked "PROJECT_MANIFEST.md already exists. Overwrite, rename to .bak, or abort?" before Phase 5 writes
- User is asked the same for `SOFTWARE_FACTORY_MANIFEST.md` before Phase 8 writes
- Selecting "Rename" renames the existing file to `.bak` before writing the new version

### Test 6: No factory yet

**Input:** The Fired Up Pizza description, answering "none" when the skill asks where the factory is.

**Expected:**
- No factory files are read and no `gc` command runs
- Every Components row is labeled `(proposed)`, and every capability names a proposed component

### Test 7: Separation

**Input:** The outputs of Test 1.

**Expected:**
- `PROJECT_MANIFEST.md` contains none of the Components names and no factory role written as an actor (Planner, Coder, Reviewer and the like)
- `SOFTWARE_FACTORY_MANIFEST.md` contains neither the project name nor any entity from its Domain Model (Customer, Order, OrderItem, MenuItem, Store, Staff); "order" and "store" appear only as the factory's own terms (a Gas City order, the bead store)

---

## Contributing

The skill is the three files in `manifest-generator/`: the procedure in `SKILL.md` and the two templates beside it.

To modify: edit the files, run the 7 smoke tests above, submit a PR.

# Muse Toolbox

A housekeeping **system** for Muse skills: when your agent's skills pile up and start overlapping, keep one ledger and one librarian.

This repo contains only the system itself — the librarian skill, an index template, the merging method, and structural examples. **It contains nobody's actual skill inventory**: an inventory is a private ledger each user builds for their own agent.

## How to use it

1. Copy `skill_librarian/` into your Muse skills directory and let your Muse read it.
2. Have your Muse inventory its own skills using [SKILLS_INDEX_TEMPLATE.md](SKILLS_INDEX_TEMPLATE.md).
3. Pick the most overlapping group and merge it into one entry point — see the structural example in [examples/example_suite.md](examples/example_suite.md). Originals are never deleted; the entry only routes.

Or skip the reading: paste the prompt card in [BOOTSTRAP.md](BOOTSTRAP.md) to your Muse and it sets everything up itself.

## Principles

1. **Inventory first.** The index is the single ledger; every install/remove updates it.
2. **Merge entry points, not content.** Originals stay; entries only orchestrate.
3. **Three gates before intake.** Usable by the runtime → audited (text-first, scripts read line by line, no telemetry) → approved by the owner.
4. **Never report counts from memory.** Read the index first.

Chinese version: [README.md](README.md)

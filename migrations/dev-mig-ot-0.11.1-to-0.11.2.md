---
description: "Remove the Archive row from the Properties table of the five installed Orbtest type files; move no artifact"
type: agent
migration:
  from: "0.11.1"
  to: "0.11.2"
orb:
  - "@v1/nuucognition/session/d1a30a4f-ff21-490b-b8b0-7e7d93daf93b#flint/nuu-flint"
orbh-fleet:
  - flint-cleanup-1122
---

> [!important] THIS FILE IS A MIGRATION. WHEN RUN, EXECUTE THE STEPS AGAINST THE WORKSPACE, THEN MARK IT FINISHED.

# Migration: Orbtest 0.11.1 → 0.11.2 (no archive folders)

Shard 0.11.2 declares no archive folder (NUU Flint Task 1362). `folders:` has no `Mesh/Archive/<Plural>/` entry, and the type files have no `Archive` row. An archived artifact stays in its folder. The Flint migration `flint-0.7.0-to-0.8.0` moves the old files of `Mesh/Archive/` into the flat section `Mesh/Sections/(Section) Archive/`. This shard migration does not move a file.

The type files install with mode `once`, so the installer never overwrites them. This migration removes the `Archive` row from the Properties table of each installed type file:

| Installed file | The value of its `Archive` row |
|----------------|---------------|
| `Mesh/Metadata/Types/(Type) Test (Orbtest Shard).md` | `Mesh/Archive/Tests/` |
| `Mesh/Metadata/Types/(Type) Run (Orbtest Shard).md` | `Mesh/Archive/Runs/` |
| `Mesh/Metadata/Types/(Type) Story (Orbtest Shard).md` | `Mesh/Archive/Stories/` |
| `Mesh/Metadata/Types/(Type) Suite (Orbtest Shard).md` | `Mesh/Archive/Suites/` |
| `Mesh/Metadata/Types/(Type) Release (Orbtest Shard).md` | `Mesh/Archive/Releases/` |

# Steps

1. **Remove the row.** For each installed file of the table, delete the one line of the Properties table whose first cell is `Archive`. Keep the frontmatter (the `id`, the tags, and each other key), the other rows, and the rest of the body as they are.
2. **Skip a missing file.** When an installed file of the table does not exist, do not write it. Name it in the report.
3. **Change nothing else.** Do not move, rename, or delete a `(Test)`, `(Run)`, `(Story)`, `(Suite)`, or `(Release)`. Do not write `Mesh/(Dashboard) Tests.md`: shard 0.11.2 installs no dashboard (NUU Flint Task 1375). The install deletes the file when it has no change, and keeps a changed copy. Name a kept copy in the report; a person decides about it. Write nothing under the `orbtest/` folder of a product.

## Verification

Run each check. When one fails, stop and report. Do not finish the migration.

1. No installed type file of the shard has an `Archive` row. This command prints nothing and exits 1:
   `grep -l '^| Archive |' "Mesh/Metadata/Types/"*"(Orbtest Shard).md"`
2. Each installed type file still has its `Tag`, `Naming`, and `Location` rows. This command prints 3 for each file:
   `grep -cE '^\| (Tag|Naming|Location) \|' "Mesh/Metadata/Types/(Type) <Name> (Orbtest Shard).md"`

Then run `flint shard migrate finish ot`. Check that `flint shard status ot` prints `No pending migrations` and version `0.11.2`.

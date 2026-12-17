# History rewrite, 2026-12-17

The history of this repository was rewritten and force-pushed on 2026-12-17.
Every commit id changed. Branch and tag names did not.

What changed in a commit: its author and committer metadata was normalised,
and where a commit message quotes a commit id of this repository, it now
quotes the new id. Commit signatures were not carried over.
In 35 of the 39 commits, file content changed as well: machine-specific
file-system paths were replaced by placeholders. The tree id in the map is the
new commit's tree.
Dates and parents are as they were, and so are the messages apart from the
one named at the end of this note.

Commit ids written down before that date refer to the old history. That
includes ids inside this repository's own records, ledgers and evidence
files, which were not edited, and ids recorded in other repositories.

`history-rewrite-2026-12.map` translates them, one commit per line:

    <old id> <new id> <tree id>

To translate an id, full or abbreviated:

    grep '^<old id>' docs/history-rewrite-2026-12.map

A lock file or workflow that pins this repository by commit id needs the new
id; the old commits are no longer part of any branch or tag.

## One changed commit message

The message of `6033031` (old id `01f5d6c`) quotes the path that was
replaced, and the same placeholder was substituted there. The other 38
messages are unchanged.

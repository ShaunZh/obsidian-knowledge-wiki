# Workflow details

## /init

1. Confirm the current directory is empty.
2. If not empty, stop immediately.
3. Create the fixed directory layout.
4. Copy the bootstrap assets into place.
5. Report the created directories and files.
6. Recommend Git as an optional next step.

## /ingest <filename>

1. Validate the filename argument.
2. Read the target raw file.
3. Create or update a source note.
4. Extract key ideas, claims, entities, and reusable topics.
5. Update or create topic/entity notes only when reuse is likely.
6. Add links.
7. Update the system index.
8. Add one short change-log entry.
9. Report created and updated files and any review concerns.

## /query <question>

1. Read the system index first.
2. Read only the most relevant notes.
3. Draft the answer from the vault.
4. If reusable, save a synthesis note.
5. Add links.
6. Add one short change-log entry.
7. Report created and updated files.

## /refine [target]

1. Determine whether a target was provided.
2. If not, inspect the latest relevant log entry and recent workflow outputs.
3. Refine structure, titles, and links.
4. Prefer fewer stronger notes.
5. Add one short change-log entry.
6. Report renamed, merged, created, and updated files.

## /lint [target]

1. Determine scope.
2. Check for weak structure and stale claims.
3. Make only safe structural changes.
4. Add one short change-log entry.
5. Report changes and remaining concerns.

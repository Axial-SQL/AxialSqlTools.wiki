`Script Object Definition` lets you generate a CREATE/ALTER script for a SQL object directly from text selected in the query editor.

<img width="622" height="365" alt="image" src="https://github.com/user-attachments/assets/bbc668cd-a7f8-4a75-ae41-b5d86f11e671" />

## How to use

1. Highlight an object name in the query window. Three-, two- and one-part qualified names are supported.
2. Run **Script Object Definition** from the Axial SQL Tools toolbar/command.
3. A new query tab opens with the generated script.

If the same object name exists in multiple places, a selection window is shown so you can choose the exact match.

## Supported object types

- Tables (with related keys/indexes/options)
- Views
- Stored procedures
- Functions
- Synonyms
- User-defined types and table types
- Triggers
- Indexes
- Constraints (PK, unique, foreign key, check, default)

## Notes

- The search runs in the current database and also in `master`.
- If nothing is selected, or the object cannot be found, the extension shows an error message.

# Database Schema Compare 

The Schema Compare window recreates Visual Studio's SQL schema comparison experience inside Axial SQL Tools. The UI layers on top of the official [Microsoft DacFx](https://learn.microsoft.com/sql/relational-databases/data-tier-applications/data-tier-applications) engine that Visual Studio uses, so this feature simply surfaces the same functionality - connections, comparison logic, and deployment script generation - without altering DacFx's behavior.
 
## Key capabilities
 
- **One-click source/target selection** – Pick whichever databases are highlighted in Object Explorer via `ScriptFactoryAccess.GetCurrentConnectionInfoFromObjectExplorer()` and load their connection metadata directly into the tool.
- **Async schema comparison** – Kick off a `SchemaComparison` job that uses `SchemaCompareDatabaseEndpoint` objects for the selected connections, then asynchronously aggregates all detected `SchemaDifference` records.
- **Actionable difference grid** – Quickly scan the results grid, which displays the `Name`, `DifferenceType`, `UpdateAction`, and friendly Source/Target object identifiers for each change.
- **Per-object T-SQL previews** – Selecting a row renders the source and target T-SQL definitions side by side through DiffPlex so it is easy to understand exactly what will be kept or removed.
- **Deployment script tab** – The generated `SchemaCompareScript` output is exposed on its own tab so you can review or copy the DacFx-authored deployment plan before executing anything.
 
## Usage
 
1. Open the **Schema Compare** window from the Axial SQL Tools menu.
2. Highlight a database (or another node with a connection) in Object Explorer and click **Set Source** or **Set Target** in the tool window to load that connection.
3. Repeat for the other side, or use **Swap** / **Clear** actions to adjust existing selections.
4. Click **Compare** to run the async schema comparison.
5. Review the results grid. Selecting a row updates the per-object diff previews on the left/right panes.
6. Switch to the **Deployment Script** tab whenever you want to read, share, or run the exact script that DacFx produced.

Because this window delegates the heavy lifting to DacFx, you can trust that comparisons and scripts will behave the same way they do inside Visual Studio.

<img alt="image" src="https://github.com/user-attachments/assets/691fd8d8-2053-40d2-a855-32f5102e14ec" />

<img alt="image" src="https://github.com/user-attachments/assets/a370bf19-0f2c-400d-a410-7fc63fa95c94" />


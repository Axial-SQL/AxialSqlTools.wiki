Enables quick scripting of existing query results as a temporary table definition with data.

Two primary reasons this feature is useful:
* It produces an easily transferable script that can be executed on another server to recreate the exact same data. This avoids the need for BCP or other data-copy tools. This approach is suitable only for reasonably small data sets. For high-performance or large-volume transfers, use the [Data Transfer](https://github.com/Axial-SQL/AxialSqlTools/wiki/BULK-Data-Transfer) feature.
* The scripted output preserves the exact data type definitions for each column. For example, there is no need to guess string lengths or whether a column is INT or BIT. This is particularly helpful during development.

Completed query results: <br/>
![script-grid-source](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/22a61bc0-d6ef-412c-aaf2-469bc5b038e2)

Run the command:<br/>
![export-as-temp-table](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/73438f04-91f4-40ab-a54c-c78860fc0dd3)

Result in the new window:<br/>
![script-grid-result](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/a77e9db1-2550-4a24-92a3-8416924c2499)

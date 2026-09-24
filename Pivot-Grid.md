Choose **Tools > Export Grid to Pivot Table** on the toolbar. 

Each pivot captures **all rows** from that grid in a new SSMS tab. It keeps its own snapshot, so changing or closing the source query does not affect it. No SQL is executed.

* Choose **Rows**, **Columns**, a calculation and **Values**, then click **Apply**.
* The optional filter uses a case-insensitive “contains” search.
* **Sort values** sorts summaries by value and cross-tabs by row grand total. Sorting applies immediately.
* Select cells and press **Ctrl+C** to copy with headers.

## View underlying rows

Double-click a value or total, press **Enter**, or choose **Show underlying rows**. Details include all matching source records, including duplicates and null values.

The resizable window shows up to 200 rows per page, with **Previous/Next** controls and an exact match count. Press **Escape** to close it. Details always match the displayed pivot; selector and filter changes take effect after **Apply**.

## Keep in mind

* Data comes from the displayed SSMS grid, so display truncation applies.
* **Treat displayed NULL as null** is enabled by default. Clear it to retain literal `NULL` text. Numeric nulls remain null.
* Text grouping is case-sensitive.
* Numeric calculations require numeric SQL columns. Very large values may need casting or rounding.
* Size limits produce an error rather than partial results. Reduce or filter the source data if a limit is reached.

<img width="1207" height="742" alt="image" src="https://github.com/user-attachments/assets/19eb7178-6c60-45ce-bf50-1aecbf312a0d" />



The [Microsoft ScriptDOM](https://github.com/microsoft/SqlScriptDOM) library, which comes with SSMS as well, enables the parsing, validation, and formatting of **any** T-SQL code.

It's strange that Microsoft doesn't make the formatting feature available in SSMS by default, but we're addressing that issue here.

The standard `SqlScriptGenerator` generates code with several aspects that I find inconvenient, and I've made additional formatting adjustments to address these:
1) The second table in the JOIN statement will be on the same line.
2) The ON clause of the JOIN will be indented by 4 spaces.
3) `CROSS/OUTER APPLY/JOIN` statements will start on a new line and be indented by 4 spaces.
4) For CASE WHEN .. THEN .. ELSE .. END statements:
   - WHEN will start on a new line and be indented by 4 spaces.
   - THEN will start on a new line and be indented by 8 spaces. The inner statement will be uniformly indented to the left.
   - ELSE will start on a new line and be indented by 4 spaces.
   - END will start on a new line.
5) Add new line between statements inside code blocks.
6) Break sproc parameters per line then there is more than 1 parameters.
7) Always upper-case built-in functions.
8) Unindent BEGIN..END code blocks.
9) Break variable definitions per line.
10) Break sproc definition parameters per line.

<img alt="image" src="https://github.com/user-attachments/assets/ea209822-f206-4ac1-9f4b-540dd3081cba" />


_Do you have more ideas what can be done better? Let me know._

These changes are made through the query tree object, ensuring compatibility with any code. 
**You need to opt-in for these additional code transformations in the settings.** 
If the additional transformations result in an error, the output will revert to the default scripting.

## Example
### The source query text:
![query-format-source-query](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/a700d7f9-6be7-4496-95a4-6b190bf3a9e6)

### The default `SqlScriptGenerator` output:
![query-format-default](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/ed33e721-ea8f-4fbe-83c4-d32d764e1c9c)

### The output with additional transformations:
![query-format-additional-changes](https://github.com/Axial-SQL/AxialSqlTools/assets/13791336/7997ac07-2b34-4123-9bde-56d7670d981d)

### Hold Shirt to select format option in specific cases:
<img width="936" height="458" alt="image" src="https://github.com/user-attachments/assets/d8e1c765-7f91-4c04-8e13-e32755a42aca" />

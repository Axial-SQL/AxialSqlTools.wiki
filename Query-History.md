A detailed log of executed queries for auditing, tracking, and quick retrieval of past executions.

Includes a simple UI for browsing recent queries:
![image](https://github.com/user-attachments/assets/309c028d-2b41-4713-b3eb-cc5c000eea70)

Target table:
![image](https://github.com/user-attachments/assets/1b14f63a-500c-4398-8268-38a40bd58e0f)

The target connection and table name are set in the extension settings.
* Leave the table name blank to use the default `dbo.QueryHistory`.
* The table is created automatically on the first insert, unless permissions prevent it.
* If the login lacks create permissions, you can create the table manually in advance.

<img alt="image" src="https://github.com/user-attachments/assets/6be9b782-d694-4669-94c8-05ceb80ff00f" />

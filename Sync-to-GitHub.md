> **⚠️ Alpha Notice**
> 
> This feature is in **alpha stage**. Expect breaking changes, incomplete features, and possible bugs.  


A basic, manually triggered "source control" tool for SQL Server. Scripts all objects from selected databases and commits them to a GitHub repository, making it easy to track DDL changes over time.

Database schemas are extracted with [DacFx](https://github.com/microsoft/DacFx) to ensure complete coverage of objects, while additional settings are exported manually.

<img alt="image" src="https://github.com/user-attachments/assets/20d38dd4-4cf2-40cc-8cd4-47b4ce8f23dd" />


<img alt="image" src="https://github.com/user-attachments/assets/0655555d-b47e-4509-a3cd-8ff52bf8de09" />


Object deletions are handled individually because current API doesn't allow me to do it in a single commit.

<img alt="image" src="https://github.com/user-attachments/assets/30a9deae-6b1f-4fa2-9842-c2cd093ac4bf" />

<img alt="image" src="https://github.com/user-attachments/assets/8ebd94d2-c1a1-4e7d-835d-62da6555c1e6" />


## How to create a token?
Navigate to [personal-access-tokens](https://github.com/settings/personal-access-tokens). <br/>
Create a new token with access to a selected repo and grant two permissions:<br/>
<img  alt="image" src="https://github.com/user-attachments/assets/a91515f8-3536-46b6-aebb-baa554dab334" />

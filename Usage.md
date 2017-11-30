### Feed from flat file:
`.\sql-inventory.ps1 -InputList SqlServers1.txt -Product SqlServers1 -MaxThreads 4 -OutputPath C:\Folder`
    
### Feed from list:
`.\sql-inventory.ps1 -InputList sqlserver1,sqlserver2,sqlserver3 -Product ad-hoc -MaxThreads 4 -OutputPath C:\Folder`
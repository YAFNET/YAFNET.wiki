Building the YAF.NET v4.x.x Source with the command line...

##### Pre-Requisites

1. [.NET 8.0 SDK or higher](https://dotnet.microsoft.com/download/visual-studio-sdks)
2. [Node.js](https://nodejs.org/en/download/current)

##### Execution

1. Install Node Packages
from inside the ..\yafsrc\YetAnotherForum.NET folder install the node packages

```
> npm install
```

2. Compile the *JS* and *CSS* files

```
> grunt
```

3. Build the YAF.NET Source from the ..\yafsrc folder

for Ms SQL Server
```
> dotnet build YAF.NET-SqlServer.sln
```

for MySQL
```
> dotnet build YAF.NET-MySql.sln
```

for PostgreSQL
```
> dotnet build YAF.NET-PostgreSQL.sln
```

for SQLite
```
> dotnet build YAF.NET-Sqlite.sln
```






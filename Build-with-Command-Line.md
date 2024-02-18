Building the YAF.NET v4.x.x Source with the command line...

##### Pre-Requisites

1. [.NET 8.0 SDK or higher](https://dotnet.microsoft.com/download/visual-studio-sdks)
2. [Node.js](https://nodejs.org/en/download/current)

##### Execution

1. Install Node Packages
from inside the ..\yafsrc\YetAnotherForum.NET folder install the node packages

``` cmd
> npm install && npm install -g ruby sass
```

2. Compile the *JS* and *CSS* files

``` cmd
> grunt
```

3. Build the YAF.NET Source from the ..\yafsrc folder

for Ms SQL Server
``` cmd
> dotnet build YAF.NET-SqlServer.sln
```

for MySQL
``` cmd
> dotnet build YAF.NET-MySql.sln
```

for PostgreSQL
``` cmd
> dotnet build YAF.NET-PostgreSQL.sln
```

for SQLite
``` cmd
> dotnet build YAF.NET-Sqlite.sln
```






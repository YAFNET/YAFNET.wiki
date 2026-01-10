Building the YAF.NET v4.x.x Source with the command line...

##### Pre-Requisites

1. [.NET 10.0 SDK or higher](https://dotnet.microsoft.com/download/visual-studio-sdks)
2. [Node.js](https://nodejs.org/en/download/current)

##### Execution

1. Install Node Packages
from inside the ..\yafsrc\YetAnotherForum.NET folder install the node packages

``` cmd
> npm install
```

2. Compile the *JS* and *CSS* files

``` cmd
> grunt
```

3. Build the YAF.NET Source from the ..\yafsrc folder

for Ms SQL Server
``` cmd
> dotnet build YAF.NET-SqlServer.slnx
```

for MySQL
``` cmd
> dotnet build YAF.NET-MySql.slnx
```

for PostgreSQL
``` cmd
> dotnet build YAF.NET-PostgreSQL.slnx
```

for SQLite
``` cmd
> dotnet build YAF.NET-Sqlite.slnx
```






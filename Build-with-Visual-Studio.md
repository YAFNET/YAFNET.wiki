Building the YAF.NET v4.x.x Source with Visual Studio...

#### Pre-Requisites

1. Visual Studio 2026 or higher
2. [.NET 10.0 SDK or higher](https://dotnet.microsoft.com/download/visual-studio-sdks)
3. [Node.js](https://nodejs.org/en/download/current)

#### Execution

1. Open `YAF.NET-SqlServer.slnx` in Visual Studio for the Ms Sql server Version (Or the `YAF.NET-MySql.slnx`, `YAF.NET-PostgreSQL.slnx`, `YAF.NET-Sqlite.slnx` depending on which database you want to use).
2. Install (Restore) the node packages from the Solution Explorer

![RestoreNpmPackages](https://github.com/YAFNET/YAFNET/assets/722575/356f6944-d245-48bb-b0a1-5f847af5094b)


3. Run the Default Grunt Task to Compile the *JS* and *CSS* Files

![taskrunner2](https://github.com/YAFNET/YAFNET/assets/722575/a67bd6da-f17f-4a09-a721-c5658f591992)

4. Build the entire solution, or run the Web Project

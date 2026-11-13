# Build YAF.NET v4 with the command line

## Requirements

1. [.NET 11.0 SDK](https://dotnet.microsoft.com/download/dotnet/11.0) or later
2. [Node.js](https://nodejs.org/en/download) (current LTS version)

## Build

1. Install the Node packages. In the `yafsrc/YetAnotherForum.NET` folder run:

   ```cmd
   npm install
   ```

2. Compile the JavaScript and CSS files (in the same folder):

   ```cmd
   npm run build
   ```

   This runs the default Grunt task. If you have installed the Grunt CLI globally (`npm install -g grunt-cli`), `grunt` works as well.

3. Build the solution for your database from the `yafsrc` folder:

   | Database             | Command                                  |
   |----------------------|------------------------------------------|
   | Microsoft SQL Server | `dotnet build YAF.NET-SqlServer.slnx`    |
   | MySQL / MariaDB      | `dotnet build YAF.NET-MySql.slnx`        |
   | PostgreSQL           | `dotnet build YAF.NET-PostgreSQL.slnx`   |
   | SQLite               | `dotnet build YAF.NET-Sqlite.slnx`       |

## Run

Start the web project from the `yafsrc/YetAnotherForum.NET` folder, e.g. for SQL Server:

```cmd
dotnet run --project YAF-SqlServer.csproj
```

Set the connection string in `appsettings.json` first (see [Installation](Installation-YAF.NET-v4.x.x#step-4-edit-appsettingsjson)). On the first start you are redirected to the installation wizard.

To run your local source in Docker instead, see [Docker - Test compose files](Docker#test-compose-files).

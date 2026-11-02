# Build YAF.NET v3 with the command line

The YAF.NET v3 source is in the [`netfx` branch](https://github.com/YAFNET/YAFNET/tree/netfx).

## Requirements

1. [.NET Framework 4.8.1 Developer Pack](https://dotnet.microsoft.com/download/dotnet-framework/net481)
2. [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2026) (MSBuild) or Visual Studio
3. [Node.js](https://nodejs.org/en/download) (current LTS version)

## Build

1. Install the Node packages. In the `yafsrc/YetAnotherForum.NET` folder run:

   ```cmd
   npm install
   ```

2. Compile the JavaScript and CSS files (in the same folder):

   ```cmd
   npx grunt
   ```

3. Build the solution for your database from the `yafsrc` folder, in a *Developer Command Prompt*:

   | Database             | Command                                        |
   |----------------------|------------------------------------------------|
   | Microsoft SQL Server | `msbuild -restore YAF.NET-SqlServer.slnx`      |
   | MySQL                | `msbuild -restore YAF.NET-MySql.slnx`          |
   | PostgreSQL           | `msbuild -restore YAF.NET-PostgreSQL.slnx`     |
   | SQLite               | `msbuild -restore YAF.NET-Sqlite.slnx`         |

# Build YAF.NET v4 with Visual Studio

## Requirements

1. Visual Studio 2026 or later, with the *ASP.NET and web development* workload
2. [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
3. [Node.js](https://nodejs.org/en/download) (current LTS version)

## Build

1. Open the solution for your database from the `yafsrc` folder:

   | Database             | Solution                   |
   |----------------------|----------------------------|
   | Microsoft SQL Server | `YAF.NET-SqlServer.slnx`   |
   | MySQL / MariaDB      | `YAF.NET-MySql.slnx`       |
   | PostgreSQL           | `YAF.NET-PostgreSQL.slnx`  |
   | SQLite               | `YAF.NET-Sqlite.slnx`      |

2. Restore the Node packages: in Solution Explorer, right-click **npm** in the web project and select **Restore Packages**.

   ![Restore npm packages](https://github.com/YAFNET/YAFNET/assets/722575/356f6944-d245-48bb-b0a1-5f847af5094b)

3. Compile the JavaScript and CSS files: open **View > Other Windows > Task Runner Explorer** and run the **default** task of the `Gruntfile.js`.

   ![Task Runner Explorer](https://github.com/YAFNET/YAFNET/assets/722575/a67bd6da-f17f-4a09-a721-c5658f591992)

4. Build the solution, or start the web project with **F5**. Set the connection string in `appsettings.json` first (see [Installation](Installation-YAF.NET-v4.x.x#step-4-edit-appsettingsjson)).

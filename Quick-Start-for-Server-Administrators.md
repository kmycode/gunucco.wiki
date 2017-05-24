## Setup server

Gunucco is being developed as ASP.NET Core, and can be launched in Mac or Linux.  
And, Gunucco uses EntityFramework. As far as it deals, you're easy to choose database server, MySQL or PostgreSQL...  
The following is an example.
* Amazon EC2 + CentOS7
* Apache
* MySQL
* dotnet
* SSL **(Recommend)**

## Change some codes

### When use other than MySQL

note: currently other than `MySQL` isn't tested enoughly.  
`MainContext.cs` constractor:

~~~~
public MainContext() : base(new DbContextOptionsBuilder().UseMySql(ConnectionString).Options)
{
}
~~~~

to

~~~~
public MainContext() : base(new DbContextOptionsBuilder().Use[Your dababase server](ConnectionString).Options)
{
}
~~~~

and change connection string in `appsettings.json`.

## Create appsettings.jspn

Create `appsettings.json` at project root folder (same as `Gunucco.csproj`) and save following:  
(`ConnectionStrings` in following sample is using MySQL. Replace `Database login id` and `Database password` to yours.

~~~~
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Uid=[Database login id];Pwd=[Database password];Database=[Database name];"
  },
  "GunuccoConfigs": {
    "ServerPath": "http://localhost:51238"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
~~~~

### GunuccoConfigs

Gunucco launches with loading configs from `appsettings.json`.

|Key|Description|
|---|---|
|`ServerPath`|Gunucco uri starts with `http://` or `https://` and don't end with `/`.|


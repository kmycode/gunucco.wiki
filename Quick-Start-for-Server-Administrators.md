## Setup server

Gunucco is being developed as ASP.NET Core, and can be launched in Mac or Linux.  
And, Gunucco uses EntityFramework. As far as it deals, you're easy to choose database server, MySQL or PostgreSQL... (NOTE: databases except for MySQL are NOT tested and checked working)  
The following is an example.
* Amazon EC2 + CentOS 7
* Apache (use proxypass)
* MySQL
* dotnet
* SSL **(Recommend)**

## Change some codes

### If use other than MySQL

Install nuget package and edit `MainContext.cs` constractor:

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
    "ServerPath": "http://localhost:51238",
    "IsDebugMode": false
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
|`IsDebugMode`|Is Gunucco on debug mode or not. Debug mode arrows some apis and functions to develop Gunucco, unit tests or so on.|

## Build

Build Gunucco with Visual Studio 2017 or later because it depends on C#7 syntax.  
Right-click project on solution explorer, and select 'Publish'. Output to directory and upload them to your server.

## Launch

~~~~
cd [Your Gunucco directory]
sudo mkdir logs
sudo chmod +w logs
sudo nohup /usr/local/bin/dotnet Gunucco.dll > /dev/null 2>&1 &
~~~~

### When kill the process

~~~~
sudo ps x
kill -KILL [dotnet process id]
~~~~
## Create appsettings.jspn

Create `appsettings.json` at project root folder (same as `Gunucco.csproj`) and save following:  
(`ConnectionStrings` in following sample is using MySQL. Replace `Your database login id` and `Your database password` to yours.

~~~~
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Uid=[Your database login id];Pwd=[Your database password];Database=Gunucco;"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
~~~~
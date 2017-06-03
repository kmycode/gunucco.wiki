## Setup server

Gunucco is being developed as ASP.NET Core, and can be launched in Mac or Linux.  
And, Gunucco uses EntityFramework. As far as it deals, you're easy to choose database server, MySQL or PostgreSQL... (NOTE: databases except for MySQL are NOT tested and checked working)  
The following is an example.
* Amazon EC2 + CentOS 7
* Apache (use proxypass)
* MySQL
* dotnet
* SSL **(Recommended)**

## Change some codes

### [optional] If use other than MySQL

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

## Create directory for media

The directory for media files isn't created automatically.  
You can make media directory anywhere, but need to give read and write permission.

~~~~
cd ~/gunucco
mkdir media
chmod +rw media
~~~~

## Create appsettings.json

Create `appsettings.json` at project root folder (same as `Gunucco.csproj`) and save following:  
(`ConnectionStrings` in following sample is using MySQL. Replace `Database login id` and `Database password` to yours.

~~~~
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Uid=[Database login id];Pwd=[Database password];Database=[Database name];"
  },
  "GunuccoConfigs": {
    "AdministratorName": "Name",
    "AdministratorUri": "http://example.com",
    "ServerPath": "http://localhost:51238",
    "MediaDirPath": "./media/",
    "IsDebugMode": false,
    "IsAllowOutsideMedias": false,
    "IsAllowHtmlContent": false,
    "IsEmailValidationNeed": true,
    "IsAllowNewSignUp": true,
    "SmtpServer": "smtp.com",
    "SmtpPort": 25,
    "SmtpSecureSocketOptions": "SslOnConnect",
    "SmtpAccountId": "administrator@gunucco.net",
    "SmtpPassword": "password",
    "MailFrom": "noreply@gunucco.net",
    "MailFromName": "Gunucco System"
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
|`AdministratorName`|Administrator full or hand name.|
|`AdministratorUri`|Administrator's HP (not need Gunucco) URI.|
|`ServerPath`|Gunucco uri starts with `http://` or `https://` and don't end with `/`.|
|`MediaDirPath`|The directory path uploaded media file will be saved at. Need to make directory manually. The path should end with `/`.|
|`IsDebugMode`|Is Gunucco on debug mode or not. Debug mode arrows some apis and functions to develop Gunucco, unit tests or so on.|
|`IsAllowOutsideMedias`|To allow post files which media source is outside (getting media file from outside servers). For security, `false` is recommended.|
|`IsAllowHtmlContent`|To allow users creating or editing HTML content. For security, `false` is recommended. If `false`, users can only delete.|
|`IsEmailValidationNeed`|When sign up, user must validate e-mail or not. If turn off this property, you MUST take measures against spams.|
|`IsAllowNewSignUp`|To allow new sign up. If this property is `false`, nobody can sign up.|
|`SmtpServer`|Part of signup validation e-mail config.|
|`SmtpPort`|Part of signup validation e-mail config.|
|`SmtpSecureSocketOptions`|Part of signup validation e-mail config.|
|`SmtpAccountId`|Part of signup validation e-mail config.|
|`SmtpPassword`|Part of signup validation e-mail config.|
|`MailFrom`|The address which signup validation email sent from. Users can reply to this mail address, so if you don't use this address, it should be starting with 'noreply' or similar words.|
|`MailFromName`|The name which signup validation email sent by.|

## Create applaunchoptions.json

Create `applaunchoptions.json` at same as `appsettings.json` directory and write following:

~~~~
{
  "ServerPort": 5000
}
~~~~

|Key|Description|
|---|---|
|`ServerPort`|Server port number dotnet runs. For example this value is `5000`, Gunucco will launch as `http://localhost:5000/`. This setting is used in server setting ex:`/etc/httpd/conf/httpd.conf` to use proxy pass. You can launth two or more Gunucco on single server by changing this value.|

## Build

Build Gunucco with Visual Studio 2017 or later because it depends on C# 7 syntax.  
Right-click project on solution explorer, and select 'Publish'. Output to directory and upload them to your server.

## Launch

~~~~
sudo [-u username] nohup /usr/local/bin/dotnet Gunucco.dll > /dev/null 2>&1 &
~~~~

### When kill the process

~~~~
sudo ps x
sudo kill -KILL [dotnet process id]
~~~~

### Checking log

If HTTP 503 (Service unavailable) or some specific errors (ex: send mail error) happened, exception log often written in logs.
Log file is written in `logs` directory. Check it to solve server problems.
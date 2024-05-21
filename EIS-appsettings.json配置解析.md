# 管理员账号--必填
管理员拥有全局控制权限
```
"Administrator": [ "***@163.com",.. ],
```
# 白名单--可选
白名单IP可以无密访问系统
```
"Whitelisting": [ "10.66.6.82" ],//白名单IP
```
# 账号后缀--可选
配置此后缀以后，账号登录可以省略这些后缀
```
EmailSuffix": "@163.com",
```
# 访问首页--必填
系统登录后默认访问页面
```
"FrontPage": "/Home/MainFrame#Home/Index",
```
# 生产环境--后续会作废掉--可选
有些代码仅在此标记为1下执行
```
"Production": "0",
```
# 登录视图--可选
系统默认登录页设置
```
"LoginView": "LoginCustomize"
```
# 外网访问地址--可选
供外网访问，例如集成钉钉，飞书审批时，需要能被外网访问到。
```
"ExternalHostUrl": "https://collect.test.com:8888",
```
# 外网地址是否可访问登录页面
```
  "AllowExternalUrlAccessLoginPage": true,
```
# 系统启动url--可选
```
"urls": "http://*:5000;Https://*:5003",
```
# 文件格式转换--可选
提供文件格式转换（docx,xlsx)->pdf->html等,安装LibreOffice.exe
```
  "FileConvert": {
    "LibreOfficeExePath": "D:\\Program Files\\LibreOffice\\program\\soffice.exe"
  },
```
# 系统缓存--必填
* CacheType：Memory 内存,Distributed 分布式
* Distributed：分布式缓存的具体配置
* _Category_：可选Redis，SQLServer
```
  "Cache": {
    "CacheType": "Memory", //Distributed
    "Distributed": {
      "Category": "Redis", //SQLServer
      "Redis": {
        "ConnectString": "",
        "InstanceName": ""
      }
    }
  },
```
# 钉钉，飞书集成--可选
审批，消息集成。配置生效后，需要在系统里面的，工作流程--钉钉设置，飞书设置 进行相应的设置。
```
  "Dingtalk": {
    "AppKey": "din********mnf",
    "AppSecret": "g6s2uX-iip*****************************qvi",
    "AgentId": 1601563632
  },
  "Feishu": {
    "AppKey": "cli_a*************0e",
    "AppSecret": "33h*********************uWo"
  },
```
# e签宝集成--可选
电子签署，审批通过的合同发起电子签署于e签宝软件。
业务菜单：电子签署（OA/Esign/Index）
参数：Host e签宝接口访问主机地址，Whitelist e签宝ip地址，访问本地回调，本地验证ip时使用，仅限此IP地址可调用。
```
  "Esign": {
    "Host": "smlopenapi.esign.cn", //openapi.esign.cn正式
    "AppKey": "7438986572",
    "AppSecret": "b89501f3e1db0ed0bb0e01f635c4932c",
    "Whitelist": "47.96.79.204;118.31.35.8"
  }
```
# 系统调度--必填
```
  "Quartz": {
    "quartz.scheduler.instanceName": "Quartz yuanyibio Scheduler"//调度实例名称
  },
```
# OpenIdConnect（IdentityServer4）集成--可选
启动此配置，系统将使用IdentityServer4登录，需要在数据库IdentityServer4中的表：Clients中增加此客户端：ClientId和表ClientSecrets中增加ClientSecret。
在表ClientRedirectUris中增加客户端地址：https://localhost:5003/signin-oidc,ClientScopes表内容 Scope字段内容包含这两项： openid,profile
```
  "Oidc": {
    "ClientId": "test.oa.mvc.hybrid",//同clients表中clientid
    "ClientSecret": "secret",//同ClientSecrets表中的 value
    "Authority": "http://10.67.17.16:5000"//identityServer4服务器地址
  },
```
# Open Api 向第三方开放api时采用JWT认证--可选
```
  "Jwt": {
    "Issuer": "eis",
    "Audience": "your_audience",--受众，暂无启用
    "SecretKey": "splTjuUzqGch2sJyJ5z5rYqQ1nRwW8mABdUZ24v/k6BgesBFdQrtYvmkainCcMkdWJLW8SN+/PPdVaOgo9CyBg=="
  }
```
# 其它三方登录集成--可选
```
"Authentication": {
  "QQ": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  },
  "Weixin": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  },
  "WorkWeixin": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  },
  "Weibo": {
    "ClientId": "**********",
    "ClientSecret":"**********"
  },
  "Alipay": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  },
  "GitHub": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  },
  "Google": {
    "ClientId": "**********",
    "ClientSecret": "**********"
  }
},
```
# 系统日志--必填
```
//参数
* ActionId  mvc action id
* ActionName mvc action name
* Broswer 浏览器
* CommandJson sql JSON格式
* CommandString sql 
* ConnectionId HttpContext.Connection.Id  标识一个特定的HTTP连接 在同一个连接上的所有请求都将共享同一个ConnectionId
* ContentType 请求内容类型
* DurationMilliseconds sql执行耗时
* Elapsed 请求耗时
* EndpointName 终结点
* Host 请求主机 10.67.17.15:5005
* Protocol  HTTP/1.1
* QueryString
* RequestId HttpContext.TraceIdentifier，一个请求一个id
* RequestMethod  GET
* RequestPath  /Basis/api/core/menu/badge
* RouteData {action: 'GetMenuBadge', area: 'Basis', controller: 'BasisApi'}
* Scheme http
* SourceContext  Serilog.AspNetCore.RequestLoggingMiddleware
* StatusCode 200
* User 用户
* ValidationState 校验状态

"Serilog": {
  "MinimumLevel": {
    "Default": "Debug", //"Verbose",  "Debug",  "Information",  "Warning",  "Error",
    "Override": {
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "WriteTo": [
    {
      "Name": "File",
      "Args": {
        "path": "/eis/logs/log-.txt",
        "outputTemplate": "[{Timestamp:HH:mm:ss} {Level}] {User} {RequestPath} {Host} {Broswer} {SourceContext}{NewLine}{Message:lj}{NewLine}{Exception}{NewLine}",
        "rollingInterval": "Day",
        "retainedFileCountLimit": 31
      }
    },
    {
      "Name": "Console",
      "Args": {
        "theme": "Serilog.Sinks.SystemConsole.Themes.AnsiConsoleTheme::Code, Serilog.Sinks.Console",
        //"theme": "Serilog.Sinks.SystemConsole.Themes.SystemConsoleTheme::Literate, Serilog.Sinks.Console",
        "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {User} {Message:lj} <s:{SourceContext}>{NewLine}{Exception}"
      }
    }
  ]
},
```
# 附件存储--必填
StorageType--存储类型：默认文件夹。
RootPath--文件存储路径
ftp--后续会删除，用minio代替。
```
  "Annex": {
    "StorageType": "Folder",
    "RootPath": "E:\\eis\\annex",
    "Ftp": {
      "Host": "",
      "Account": "",
      "Password": ""
    }
  },
```
# MinIO分布式文件存储--可选
当启用此配置后，附件如果选择的存储方式为minio时，附件仍然会上传到本地服务器文件夹下，此后minio调度会定期将文件转移到分布式文件存储，并将本地文件删除。
```
  "MinIO": {
    "Endpoint": "10.6.3.36:9090",//注意格式，不带http或https
    "AccessKey": "administrator",//用户
    "SecretKey": "123456789",//密码
    "Region": "",//区域（忽略）
    "SessionToken": "",//忽略
    "SSL": false//是否为https
  },
```
# 邮箱服务器--必填
用于发送系统邮件
```
  "MailKit": {
    "Host": "smtp.****.com",
    "Port": "25",
    "SenderName": "信息部",
    "SenderEmail": "ehr@**.com",
    "Account": "ehr@**.com",
    "Password": "******",
    "Security": false
  },
```
# 短信发送--可选
```
  "Sms": {
    "AccessKeyId": "",
    "AccessKeySecret": "",
    "Api": ""
  },
```
# Wopi预览编辑offile文档---可选
启用wopi配置，可以在线预览编辑offile文档
1. 需要部署officeonline场，https://docs.microsoft.com/zh-cn/officeonlineserver/deploy-office-online-server
1. 部署wopihost服务
```
  "Wopi": {
    "OfficeOnlineUrl": "http://10.6.3.22", //officeonline 场地址
    "HostUrl": "http://10.67.17.15:5001", //wopihost
    "Discovery": {
      "NetZone": "InternalHttp",
      "RefreshInterval": "12:00:00"
    }
  },
```
# 数据连接--必填
```
  "ConnectionString": {
    "ConnectionString": "Data Source=.;Initial Catalog=db;User ID=sa;Password=***;Enlist=false;Max Pool SIZE=500;Min Pool SIZE=50;MultipleActiveResultSets=True",
    "Dialect": "Mssql",
    "Slaves": [
      {
        "ConnectionString": "Data Source=.;Initial Catalog=db;User ID=sa;Password=***;Enlist=false;Max Pool SIZE=500;Min Pool SIZE=50;MultipleActiveResultSets=True",
        "Weight": 1,
        "Attach": 1
      }
    ]
  },
  "Thirdparty": {
    "EHR": {
      "ConnectionString": "Data Source=.;Initial Catalog=otherdb;User ID=sa;Password=***;",
      "Dialect": "Mssql"
    }
  }
```

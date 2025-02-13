# 准备
[参考地址](https://learn.microsoft.com/zh-cn/officeonlineserver/deploy-office-online-server)
* 一台域控服务器，一台加入域的机器。服务器必须是 Windows Server 2012 R2、Windows Server 2016 或 Windows Server 2019 或 Windows Server 2022。
> *  Windows Server 2016 需要 Office Online Server 2017 年 4 月或更高版本。
> * Windows Server 2019 需要 Office Online Server 2021 年 7 月补丁或更高版本。
> * Windows Server 2022 需要 Office Online Server 2021 年 11 月补丁或更高版本。
# 第 1 步：安装 Office Online Server 必备软件
## 安装 Office Online Server
1. 以管理员身份打开 Microsoft PowerShell 提示符，然后运行此命令示例来安装必需的角色和服务。   
**Windows Server 2012 R2:**
```
Add-WindowsFeature Web-Server,Web-Mgmt-Tools,Web-Mgmt-Console,Web-WebServer,Web-Common-Http,Web-Default-Doc,Web-Static-Content,Web-Performance,Web-Stat-Compression,Web-Dyn-Compression,Web-Security,Web-Filtering,Web-Windows-Auth,Web-App-Dev,Web-Net-Ext45,Web-Asp-Net45,Web-ISAPI-Ext,Web-ISAPI-Filter,Web-Includes,InkandHandwritingServices,NET-Framework-Features,NET-Framework-Core,NET-HTTP-Activation,NET-Non-HTTP-Activ,NET-WCF-HTTP-Activation45,Windows-Identity-Foundation,Server-Media-Foundation
```   
**Windows Server 2016、2019、2022：**   
```
Add-WindowsFeature Web-Server,Web-Mgmt-Tools,Web-Mgmt-Console,Web-WebServer,Web-Common-Http,Web-Default-Doc,Web-Static-Content,Web-Performance,Web-Stat-Compression,Web-Dyn-Compression,Web-Security,Web-Filtering,Web-Windows-Auth,Web-App-Dev,Web-Net-Ext45,Web-Asp-Net45,Web-ISAPI-Ext,Web-ISAPI-Filter,Web-Includes,NET-Framework-Features,NET-Framework-45-Features,NET-Framework-Core,NET-Framework-45-Core,NET-HTTP-Activation,NET-Non-HTTP-Activ,NET-WCF-HTTP-Activation45,Windows-Identity-Foundation,Server-Media-Foundation
```   
如果出现提示，请重新启动服务器。  
2. 安装以下软件：   
[.NET Framework 4.5.2](https://go.microsoft.com/fwlink/p/?LinkId=510096)

[Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/download/details.aspx?id=40784)

[Visual C++ Redistributable for Visual Studio 2015](https://go.microsoft.com/fwlink/p/?LinkId=620071)

[Microsoft.IdentityModel.Extention.dll](https://go.microsoft.com/fwlink/p/?LinkId=620072)  
## 步骤 2：安装 Office Online Server
https://learn.microsoft.com/zh-cn/officeonlineserver/deploy-office-online-server
## 第 3 步：安装 Office Online Server 语言包
https://learn.microsoft.com/zh-cn/officeonlineserver/deploy-office-online-server
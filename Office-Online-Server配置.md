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
# 部署 Office Online Server 场
## 部署使用 HTTP 的单服务器 Office Online Server 场
```
New-OfficeWebAppsFarm -InternalURL "http://servername" -AllowHttp -EditingEnabled
```
## 部署使用 HTTPS 的单服务器 Office Online Server 场
```
New-OfficeWebAppsFarm -InternalUrl "https://server.contoso.com" -ExternalUrl "https://wacweb01.contoso.com" -CertificateName "OfficeWebApps Certificate" -EditingEnabled
```  
-CertificateName  "OfficeWebApps Certificate"
证书友好名称，打开IIS ，证书，导入个人证书。
# New-OfficeWebAppsFarm 参数详解
https://learn.microsoft.com/zh-cn/powershell/module/officewebapps/New-OfficeWebAppsFarm?view=officewebapps-ps  
本示例在本地服务器上创建一个Office Online Server场，该服务器场已在浏览器中为 Office 启用编辑。 在本示例中，内部用户和外部用户仅使用一个 URL。 “证书名称”值是显示在计算机证书存储中的证书的友好名称。
```
New-OfficeWebAppsFarm -ExternalUrl "https://office.contoso.com" -CertificateName "Office Server Cert" -EditingEnabled:$true
```
# Set-OfficeWebAppsFarm 参数详解
https://learn.microsoft.com/zh-cn/powershell/module/officewebapps/set-officewebappsfarm?view=officewebapps-ps  
本示例在浏览器中启用 Office 的编辑功能。  
```
Set-OfficeWebAppsFarm -EditingEnabled:$true
```

***
# 常见参数及问题
1. 修改相关配置参数使用 set-officewebappsfarm  
-CacheSizeInGB： 最大缓存文件大小 单位GB 默认为15GB
```
set-officewebappsfarm CacheSizeInGB 30
```
2. 修改支持office文件大小 默认10M  
修改配置，设置允许可预览的文件大小（50M），在Office Online Server 的服务器的两个文件  
C:\Program Files\Microsoft Office Web Apps\OpenFromUrlWeb\Settings_Service.ini  
C:\Program Files\Microsoft Office Web Apps\OpenFromUrlHost\Settings_Service.ini  
在末尾添加这一行  
OpenFromUrlMaxFileSizeInKBytes=(System.Int32)512000  
1. 字体  
Office Online Server 的服务器默认显示”C://windows/font”下所有启用的字体。  
要预览特殊字体，需要在 Office Online Server服务器安装字体，复制到”C://windows/font”下。  


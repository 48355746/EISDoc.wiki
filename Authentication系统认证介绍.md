# 双因素认证
* 用户登录后，在"账号设置"处开启双因素身份认证。
* 支持手机，邮箱，身份验证器APP。
* 身份验证器APP
> 下载两因素身份验证器应用程序，例如 Microsoft Authenticator [Windows Phone](https://go.microsoft.com/fwlink/?Linkid=825071), [Android](https://go.microsoft.com/fwlink/?Linkid=825072) 和 [iOS](https://go.microsoft.com/fwlink/?Linkid=825073) 或 Google Authenticator [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en) 和 [iOS](https://itunes.apple.com/us/app/google-authenticator/id388497605?mt=8).
# 外部认证
* 支持OpenIdConnect,钉钉,飞书,微信,工作微信,微博,Alipay,QQ,google,github等。
* 集成钉钉和飞书后，审批服务自动应用。
```
//appsettings.json配置如下
  "Authentication": {
    "Oidc": {
      "ClientId": "snk.oa.mvc.hybrid",
      "ClientSecret": "secret",
      "Authority": "http://identityserver4"
    },
    "Dingtalk": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret",
      "AgentId": 1601563632,
    },
    "Feishu": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "Jwt": {
      "Issuer": "your_issuer",
      "Audience": "your_audience",
      "SecretKey": "your_secret"
    },
    "QQ": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "Weixin": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "WorkWeixin": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "Weibo": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "Alipay": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "GitHub": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    },
    "Google": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    }
  }
```
# SSO认证。
1. 本系统授权给三方系统appid，appsecret
2. 三方系统使用appid和appsecret获取访问令牌
```
//Post 
$.post(rootPath+'/external/api/open/access_token',{"AppId":"your_appid","AppSecret":"your_appsecret"},function(result){
    if(result.success){
       let token=result.data;
    }
})
```
3. 利用访问令牌，以及用户手机号，获取本系统访问地址
```
//设置headers。Authorization：'Bearer your_access_token'。
$.post(rootPath+'/external/api/open/sso',{"Mobile":"your_mobile"},function(result){
   if(result.success){
       //完成跳转
       location.href=result.data;
    }
})
```
# 企业微信SSO
* 配置企业可信IP
如何获得企业IP？(https://developer.work.weixin.qq.com/document/path/90487)
用postman测试里面的api，错误会显示配置IP

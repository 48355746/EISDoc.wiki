# 双因素认证
* 用户登录后，在"账号设置"处开启双因素身份认证。
* 支持手机，邮箱，身份验证器APP。
* 身份验证器APP
> 下载两因素身份验证器应用程序，例如 Microsoft Authenticator [Windows Phone](https://go.microsoft.com/fwlink/?Linkid=825071), [Android](https://go.microsoft.com/fwlink/?Linkid=825072) 和 [iOS](https://go.microsoft.com/fwlink/?Linkid=825073) 或 Google Authenticator [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en) 和 [iOS](https://itunes.apple.com/us/app/google-authenticator/id388497605?mt=8).
# 外部认证
* 支持OpenIdConnect,钉钉,飞书,微信,工作微信,微博,Alipay,QQ,google,github等。
```
//appsettings.json配置如下
  "Authentication": {
    "Oidc": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret",
      "Authority": "https://localhost:5001"
    },
    "Jwt": {
      "Issuer": "your_issuer",
      "Audience": "your_audience",
      "SecretKey": "your_secretkey"
    },
    "Dingtalk": {
      "ClientId": "your_clientid",
      "ClientSecret": "your_secret"
    }
  }
```
# SSO外部系统单点登录本系统。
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

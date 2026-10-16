# `appsettings.json` 配置说明

## 1. 适用范围

本文说明主示例站点的配置文件：

- 基础配置：`samples/Eis.WebHost/appsettings.json`
- 开发环境覆盖：`samples/Eis.WebHost/appsettings.Development.json`

主站在 `Program.cs` 中通过 `WebApplication.CreateBuilder(args)` 创建。配置会按 ASP.NET Core 默认规则加载：基础 `appsettings.json`、环境文件 `appsettings.{Environment}.json`、开发环境的用户机密、环境变量和命令行参数；后加载的同名项会覆盖前面的值。

> `wopi/WopiHost/appsettings.json` 是独立 WOPI Host 进程的配置，不属于本文的主站配置范围。它当前主要用于设置监听地址 `urls` 和基础 `Logging`。

## 2. 安全与部署原则

- 不要将生产环境的密码、连接字符串、API Key、证书密码直接提交到仓库。
- 建议在 `appsettings.Production.json`、部署平台的密钥库或环境变量中注入敏感值。
- 环境变量使用双下划线表示层级。例如：

  ```powershell
  $env:ConnectionString__ConnectionString = 'Data Source=db.example.com;Initial Catalog=Eis;...'
  $env:App__Name__ZhCn = '示例信息系统'
  $env:App__ExternalHostUrl = 'https://eis.example.com'
  $env:Esign__AppSecret = 'replace-with-secret'
  $env:OpenIddict__SigningCertificatePassword = 'replace-with-secret'
  $env:Annex__MinIO__SecretKey = 'replace-with-secret'
  ```

- 示例配置中已有的账号、密码、密钥、IP 和域名均应视为待替换的部署样例；用于真实环境前应改为本环境的值，并在已泄露时及时轮换。
- `appsettings.json` 包含 `//` 注释。保留该格式时应使用 ASP.NET Core 配置加载器读取，不要用严格 JSON 解析器直接处理。

## 3. 基础应用配置

| 配置项 | 类型 | 说明 |
| --- | --- | --- |
| `App:Name:En` | string | 英文系统名称。 |
| `App:Name:ZhCn` | string | 简体中文系统名称。 |
| `App:Name:Ja` | string | 日文系统名称。 |
| `App:Name:ZhTW` | string | 繁体中文系统名称。 |
| `App:Copyright` | string | 版权信息，通常填写组织名称。已授权的环境不应随意变更。 |
| `App:Version` | string | 应用显示版本。 |
| `App:License` | string/null | 授权码；未配置可能限制部分能力。建议通过环境变量或密钥库提供。 |
| `App:Administrator` | string[] | 管理员邮箱列表。`Serilog` 的 `BatchEmail` 通道会将错误日志发送给这些地址。 |
| `App:Whitelisting` | string[] | IP 白名单。登录逻辑会识别白名单来源；按数组逐项填写 IP。 |
| `App:EmailSuffix` | string | 用户名统一后缀，例如 `@example.com`。登录、外部身份映射及部分人员同步会使用它拼接账号。留空表示不追加后缀。 |
| `App:FrontPage` | string | 用户登录成功后的默认跳转路径。 |
| `App:LoginView` | string/null | 自定义登录视图名称；为空时使用默认 `Login` 视图。示例 `LoginCustomize`。 |
| `App:ExternalHostUrl` | string/null | 外网可访问的主站根地址，用于钉钉、飞书、企业微信、Teams、外部资料收集和附件下载链接等回调/跳转地址。应使用稳定的公网 HTTPS 地址，末尾不必带 `/`。 |
| `App:AllowExternalUrlAccessLoginPage` | bool | 外部访问场景是否允许打开登录页。`false` 时外部主机访问登录页会被拒绝。 |
| `AllowedHosts` | string | ASP.NET Core Host 过滤规则。`*` 表示不限制；生产环境建议填写实际域名。 |
| `urls` | string | 可选的 ASP.NET Core 监听地址，例如 `http://*:5000`。当前示例为注释状态。反向代理部署时通常由宿主或容器端口映射控制。 |

应用名称不再使用顶层 `AppName`。运行时会根据当前区域性从 `App:Name` 选择名称：`zh-CN`/`zh-Hans` 使用 `ZhCn`，`zh-TW`/`zh-Hant`/`zh-HK`/`zh-MO` 使用 `ZhTW`，`ja`/`ja-JP` 使用 `Ja`，以 `en` 开头的区域性使用 `En`。未匹配的区域性返回空名称。

基础配置示例：

```jsonc
{
  "App": {
    "Name": {
      "En": "Example Information System",
      "ZhCn": "示例信息系统",
      "Ja": "サンプル情報システム",
      "ZhTW": "範例資訊系統"
    },
    "Copyright": "Example Corp.",
    "Version": "8.0",
    "License": null,
    "Administrator": ["ops@example.com"],
    "EmailSuffix": "@example.com",
    "FrontPage": "/OA/Portal/Index",
    "ExternalHostUrl": "https://eis.example.com",
    "AllowExternalUrlAccessLoginPage": false
  },
  "AllowedHosts": "eis.example.com"
}
```

## 4. 基础设施与业务集成

### 4.1 文件转换：`FileConvert`

配置存在时会注册文件转换服务。服务器必须安装 LibreOffice，并保证应用进程能够执行配置中的程序。

| 配置项 | 说明 |
| --- | --- |
| `FileConvert.LibreOfficeExePath` | `soffice.exe` 的绝对路径。Windows 路径中的反斜杠需要写成 `\\`。 |

```jsonc
"FileConvert": {
  "LibreOfficeExePath": "D:\\LibreOffice\\program\\soffice.exe"
}
```

### 4.2 电子签章：`Esign`

| 配置项 | 说明 |
| --- | --- |
| `Esign.Host` | e 签宝 OpenAPI 主机名。应按沙箱或正式环境选择。 |
| `Esign.AppKey` | 应用标识，敏感配置。 |
| `Esign.AppSecret` | 应用密钥，必须通过机密配置注入。 |
| `Esign.Whitelist` | e 签宝回调来源 IP 白名单；多个 IP 使用分号分隔。 |

### 4.3 定时任务：`Quartz`

`Quartz.Enabled` 控制当前应用实例是否加载调度服务，`QuartzCluster.Enabled` 控制启用后采用内存存储还是 SQL Server 集群存储。配置在应用启动时读取，修改后需要重启当前实例。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `Quartz.Enabled` | `true` | 当前实例的调度总开关。为 `false` 时直接跳过注册，不加载 Quartz、调度后台服务或 `ISchedulerService`，也不读取和校验集群配置。缺省为 `true` 以兼容旧配置。 |
| `Quartz.quartz.scheduler.instanceName` | 建议显式配置 | 非集群模式的调度器名称，兼容 Quartz 的扁平配置格式。也可使用 `Quartz.Scheduler.InstanceName`；集群模式以 `QuartzCluster.InstanceName` 为准。 |
| `QuartzCluster.Enabled` | `false` | 是否启用 SQL Server 持久化集群。为 `false` 时使用内存存储。 |
| `QuartzCluster.InstanceName` | 空字符串 | 集群共享的调度器名称，启用集群时必填。对应 Quartz 表中的 `SCHED_NAME`，同一集群全部节点必须相同。 |
| `QuartzCluster.ConnectionStringName` | `Quartz` | `Thirdparty` 下的连接节点名。例如 `Quartz` 对应 `Thirdparty.Quartz`，并非标准 `ConnectionStrings` 节点中的名称。 |
| `QuartzCluster.TablePrefix` | `QRTZ_` | Quartz 表前缀，必须与已准备的表结构一致。同一集群全部节点必须相同。 |
| `QuartzCluster.CheckinInterval` | `00:00:10` | 节点心跳间隔，TimeSpan 格式，必须大于零。 |
| `QuartzCluster.CheckinMisfireThreshold` | `00:00:30` | 心跳逾期后的额外容忍时间，TimeSpan 格式，必须大于零。不是业务任务的超时或 Cron 错过触发策略。 |

未配置 `Quartz` 节点时不注册调度服务；如果同时要求启用 `QuartzCluster`，会报缺少 `Quartz` 节点的配置错误。线程池当前由代码设置为最多并发执行 10 个任务；同一个 Job 的执行互斥另行约束。

#### 部署模式

| 部署方式 | 配置 | 行为 |
| --- | --- | --- |
| 当前实例不执行调度 | `Quartz.Enabled=false` | 不加载调度服务。当前实例上的任务管理接口也无法操作调度，需要将相关请求路由到启用调度的实例。 |
| 单实例调度 | `Quartz.Enabled=true`，`QuartzCluster.Enabled=false` | 使用本机内存存储。多个节点同时这样启用时，会各自注册并执行任务，不具备跨节点互斥。 |
| 集群调度 | 两个 `Enabled` 均为 `true` | 节点共享 SQL Server 中的计划、触发器和执行状态，由 Quartz 协调任务领取。 |

多节点 Web 部署也可以仅指定一个节点启用内存调度，其他节点关闭 Quartz。这种方式没有自动故障接管；发布时需避免新旧调度实例重叠运行。

#### 配置示例

以下示例默认开启当前实例调度、关闭集群。启用集群前，需要填写三方连接并将 `QuartzCluster.Enabled` 设为 `true`：

```json
{
  "Quartz": {
    "Enabled": true,
    "quartz.scheduler.instanceName": "EIS Production Scheduler"
  },
  "QuartzCluster": {
    "Enabled": false,
    "InstanceName": "EIS Production Scheduler",
    "ConnectionStringName": "Quartz",
    "TablePrefix": "QRTZ_",
    "CheckinInterval": "00:00:10",
    "CheckinMisfireThreshold": "00:00:30"
  },
  "Thirdparty": {
    "Quartz": {
      "ConnectionString": "",
      "Dialect": "Mssql"
    }
  }
}
```

注册持久化存储时，从 `Thirdparty:{ConnectionStringName}` 读取 `ConnectionString` 和 `Dialect`；管理锁通过 `IConnectionFactory.CreateThirdpartyConnection` 获取同一三方连接。当前集群实现只支持 `Mssql`。仅在标准 `ConnectionStrings` 节点配置 Quartz 连接不会生效。

部署时可使用以下环境变量覆盖，连接串通过密钥库注入实际值：

```powershell
$env:Quartz__Enabled = 'true'
$env:QuartzCluster__Enabled = 'true'
$env:QuartzCluster__InstanceName = 'EIS Production Scheduler'
$env:Thirdparty__Quartz__ConnectionString = '<由部署密钥提供的 SQL Server 连接串>'
```

#### 集群数据库与节点要求

- 全部节点必须使用相同的 Quartz 数据库、表前缀、`QuartzCluster.InstanceName` 和业务主数据库。节点实例 ID 由代码自动生成，不应为各节点复制固定 ID，也不应把共享的 `InstanceName` 改成机器名称。
- 当前使用 Quartz 4.5.0。部署时需准备匹配版本的 [SQL Server 建表脚本](https://github.com/quartznet/quartznet/blob/v4.5.0/database/tables/tables_sqlServer.sql)；已有旧表时使用对应版本的迁移脚本。官方初始化脚本包含删除重建逻辑，执行前核对数据库名称及 `@DropDb`，不要覆盖正在使用的调度数据。
- 代码采用 `SchemaProvisioning.Validate`：启动时校验表结构，不自动创建数据库、建表或升级已有表。账号需要 Quartz 表的读写权限以及获取 SQL Server 应用锁的权限。
- JobDataMap 按字符串保存，持久化存储使用 System.Text.Json。Job 实现必须在可能领取该任务的节点上可用；节点时钟应保持同步。
- 使用本地文件的任务必须核查文件可见性，例如附件同步任务不能假设任意领取节点都能访问另一个节点的本地目录。

#### 注册、更新与暂停恢复

启动注册、运行/更新、单个暂停和全部暂停由共享管理锁串行协调，避免多节点同时修改。集群模式使用 SQL Server 事务应用锁；等待超过 60 秒失败，锁随事务结束释放。执行互斥则由 Quartz 负责，按 `JobGroup + JobName` 构成的 `JobKey` 限制同一任务并发；同一个 Job 类使用不同 Key 仍属于不同任务。

节点启动时，已有系统任务不重复插入；只补建业务状态为 `Running` 的缺失计划。已有 Quartz 计划会保留，不自动恢复暂停或重置触发时间。发现业务表中重复任务身份时会明确报错，需要先核对并整理重复记录。

管理页面的“运行”表示应用当前配置并恢复计划，不是立即执行一次。相同计划保留触发时间；Cron、开始或结束时间改变时更新原任务及触发器，不删除重建 Job。“暂停全部”逐个暂停业务任务，之后可单独恢复；暂停不会中断已经开始的任务。

已经创建计划的 `JobName`、`JobGroup` 应保持稳定。直接编辑或删除 `FapScheduler` 记录不等于更新或删除 Quartz 中的持久化计划。业务表和 Quartz 存储没有共同事务，管理操作中断时可能出现显示状态与实际状态不一致，需核对后重试运行或暂停。集群也不能代替关键业务的幂等、唯一性约束及外部接口去重。

#### 切换业务数据库与环境隔离

**不同业务数据库应使用不同的 `QuartzCluster.InstanceName`，即使共用同一个 `Thirdparty.Quartz` 数据库。** 例如生产库使用 `EIS Production Scheduler`，测试库使用 `EIS Test Scheduler`；连接各自业务库的全部节点使用各自一致的名称。

只切换业务主库、却保留原 Quartz 数据库和原集群名称，会继续访问原来的 Job。新业务库中的任务名称可能相同，而业务 Fid、参数或计划不同，因此可能出现任务身份或归属冲突。独立环境应调整集群名称或使用独立 Quartz 数据库，再重启应用；不要直接覆盖或清空另一个环境的调度计划。

如果是原业务数据库迁移，需先停止相关调度节点，核对任务 Fid、参数和计划后协调迁移；不能仅通过更改名称，把原计划当成新环境重新启动。生产启用前仍需完成 SQL Server 双节点的并发执行、重启与故障接管验证。

实现与后续验证说明见 [Quartz 集群改造](../src/Eis.Core/Scheduler/README.md)。

### 4.4 OpenID Connect 服务端：`OpenIddict`

`OpenIddict.Enabled` 为 `true` 时，主站会启用授权码、混合和刷新令牌流程，并暴露以下端点：

- `/connect/authorize`
- `/connect/token`
- `/connect/userinfo`
- `/connect/logout`
- `/connect/revocation`

| 配置项 | 说明 |
| --- | --- |
| `Enabled` | 是否启用服务端。设置为 `false` 可关闭该模块。 |
| `Issuer` | 对外稳定的颁发者地址，例如 `https://sso.example.com/`。生产环境必须明确设置为外部可访问的 HTTPS 地址。 |
| `ConnectionString` | OpenIddict 协议表的数据库连接串。留空时复用 `ConnectionString.ConnectionString`。 |
| `AutoMigrate` | 启动时是否自动执行 OpenIddict 的 EF Core 数据库迁移。生产环境应按变更管理策略决定是否启用。 |
| `AccessTokenLifetimeMinutes` | 访问令牌有效期，单位为分钟。 |
| `RefreshTokenLifetimeDays` | 刷新令牌有效期，单位为天。 |
| `SigningCertificatePath` / `SigningCertificatePassword` | 生产环境签名 PFX 证书及其密码。 |
| `EncryptionCertificatePath` / `EncryptionCertificatePassword` | 生产环境加密 PFX 证书及其密码。 |

开发环境可使用开发证书；非开发环境应配置可用的签名和加密 PFX 证书。客户端管理和接入方式见 `openid-connect.md`。

### 4.5 外部认证：`Authentication`

整个 `Authentication` 节点在示例配置中处于注释状态。仅取消需要的子节点注释，系统才会注册相应认证方式。

| 子节点 | 关键字段 | 用途 |
| --- | --- | --- |
| `Authentication.Oidc` | `ClientId`、`ClientSecret`、`Authority` | 通用 OpenID Connect 客户端登录。 |
| `Authentication.Jwt` | `Issuer`、`Audience`、`SecretKey` | JWT Bearer 认证。 |
| `Authentication.Dingtalk` | `ClientId`、`ClientSecret`、`AgentId` | 钉钉认证和审批集成。 |
| `Authentication.Feishu` | `ClientId`、`ClientSecret` | 飞书认证和审批集成。 |
| `Authentication.WorkWeixin` | `ClientId`、`ClientSecret`、`AgentId` | 企业微信认证和审批集成。 |
| `Authentication.AzureAd` | `Instance`、`Domain`、`TenantId`、`ClientId`、`ClientSecret`、`CallbackPath` | Microsoft Entra ID/Azure AD 登录。 |
| `Authentication.QQ`、`Weixin`、`Weibo`、`Alipay`、`GitHub`、`Google` | `ClientId`、`ClientSecret` | 对应的第三方登录。 |

钉钉、飞书、企业微信和 Teams/Azure AD 的外部跳转地址会使用 `App:ExternalHostUrl`；启用前需确认第三方平台的回调地址与该地址一致。

## 5. 可观测性与通知

### 5.1 日志：`Serilog`

`Serilog.MinimumLevel` 控制日志级别，`Override` 可降低指定框架命名空间的日志噪声。常用级别由低到高为 `Verbose`、`Debug`、`Information`、`Warning`、`Error`、`Fatal`。

`Serilog.WriteTo` 是输出通道数组，当前配置可包含：

| `Name` | 作用 | 常用参数 |
| --- | --- | --- |
| `Console` | 输出至控制台。 | `theme`、`outputTemplate` |
| `BatchEmail` | 批量发送错误告警邮件。 | `restrictedToMinimumLevel`、`outputTemplate` |
| `Database` | 将告警日志写入数据库。 | `restrictedToMinimumLevel`、`outputTemplate` |
| `UserAudit` | 将用户操作审计批量写入主业务库的 `FapUserAuditLog`。 | `restrictedToMinimumLevel`、`batchPostingLimit`、`periodSeconds` |
| `File` | 写入滚动文件日志。 | `path`、`rollingInterval`、`retainedFileCountLimit` |
| `Seq` | 发送日志到 Seq 服务。 | `serverUrl`、`apiKey`、`eventBodyLimitBytes` |

- `BatchEmail` 要同时配置 `App:Administrator` 和 `MailKit`，否则没有可用的告警收件人或 SMTP 配置。
- `File.path` 的目录必须对应用进程可写；示例按天滚动并保留 31 个文件。
- `Seq.apiKey` 属于机密信息，应使用环境变量或密钥库覆盖。

#### `Serilog` 用户审计配置

主站在 `AddSerilogLogging` 中注册 `UserAudit` 输出通道，使用独立数据库连接批量写入 `FapUserAuditLog`。它与 `Database` 告警通道用途不同，连接通过 `IConnectionFactory.CreateConnection()` 获取，使用主业务数据库，不使用 `Thirdparty.Quartz`。

在现有 `Serilog.WriteTo` 数组中增加以下 `UserAudit` 项即可配置审计输出参数。下面展示完整的最小示例；合并时保留现有的其他输出通道和日志级别覆盖配置：

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information"
    },
    "WriteTo": [
      {
        "Name": "UserAudit",
        "Args": {
          "restrictedToMinimumLevel": "Information",
          "batchPostingLimit": 20,
          "periodSeconds": 10
        }
      }
    ]
  }
}
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `Args.restrictedToMinimumLevel` | `Information` | 审计通道接收的最低日志级别，例如 `Information`、`Warning`、`Error`。普通请求完成日志通常为 `Information`，提高到 `Warning` 会过滤正常操作审计。 |
| `Args.batchPostingLimit` | `20` | 每批最多写入的事件数量，小于 `1` 时按 `1` 处理。 |
| `Args.periodSeconds` | `10` | 批处理周期，单位为秒，小于 `1` 时按 `1` 处理。 |

**当前没有 `UserAudit.Enabled` 开关。** 主站通过代码注册审计通道，即使没有配置 `WriteTo` 中的 `UserAudit` 项，也会按默认参数运行；删除该配置项不会关闭审计。`outputTemplate` 不控制审计表字段，队列上限目前由代码固定为 `10000`。

Serilog 全局最低级别和适用的 `Override` 同样影响审计：日志如果在进入通道前已被过滤，单独将审计通道设为 `Information` 不能恢复这些事件。需要记录普通操作时，应确保请求完成日志允许以 `Information` 输出。

审计内容与控制方式：

- 只有带 `UserAudit=true` 标记的事件会写入，`IgnoreUserAudit=true` 优先排除。默认 MVC 过滤器为已认证用户的操作生成标记；登录、登出等认证入口显式记录实际认证结果，普通 GET 登录页和 Cookie 恢复不作为登录事件。
- 控制器方法可使用 `[UserAudit]` 声明事件类型、描述、模块和业务对象参数路径。例如 `[UserAudit("Approve", "审批单据", TableNameArgument = "model.TableName", FidArgument = "model.Fid")]`。`EventTypeArgument` 可从字符串或枚举参数读取动态事件类型。
- 使用 `[IgnoreUserAudit]` 排除控制器或方法的审计，并保留普通请求诊断。方法上的 `[UserAudit]` 可覆盖控制器上的忽略设置；方法同时声明两种特性时，以忽略为准。在线用户轮询应排除，`/onlinehub` 事件在审计通道中也会被过滤。
- 审计记录包含 UTC 事件时间、操作人、租户、模块、业务表/记录标识、结果、来源 IP、请求路径和耗时等字段；操作人信息在动作执行前采集，避免登出后丢失身份。
- `ExtraData` 只保存经过动作过滤器清理的参数；密码、Token、密钥、验证码、连接串等按字段名过滤，文件和流等参数跳过。不将 QueryString、SQL 分析信息、任意日志属性或渲染后的异常消息写入审计表。业务新增敏感参数时仍需核查过滤规则。

审计采用内存队列批处理，首条事件不立即写入；写入是尽力而为，不与业务事务绑定，也不是持久化消息队列。进程异常退出、队列达到上限或数据库不可用时不能保证记录完整。部署时应确认 `FapUserAuditLog` 表已准备、主库账号具备写入权限，并验证实际操作能生成记录。

### 5.2 邮件：`MailKit`

邮件服务在主站启动时注册；要实际发送邮件，需配置完整 SMTP 信息：

```jsonc
"MailKit": {
  "Host": "smtp.example.com",
  "Port": "587",
  "SenderName": "信息系统",
  "SenderEmail": "noreply@example.com",
  "Account": "noreply@example.com",
  "Password": "<通过机密配置提供>",
  "Security": true
}
```

`Security` 应与 SMTP 服务商要求一致；生产环境优先使用 TLS 端口和独立的应用专用密码。

### 5.3 短信：`Sms`

`Sms` 节点存在时会注册短信服务。空字符串也会使服务完成注册，因此仅保留空配置并不能完成短信发送。

| 配置项 | 说明 |
| --- | --- |
| `Sms.AccessKeyId` | 短信服务访问标识。 |
| `Sms.AccessKeySecret` | 短信服务密钥。 |
| `Sms.Api` | 短信服务 API 地址。 |

### 5.4 消息发件箱：`MessageOutbox`

邮件、站内消息、外部即时消息、外部待办以及工作流外部同步操作会先写入 `FapOutbox`，再由后台服务异步投递。投递异常会按退避策略重试；达到最大次数或遇到不可恢复的载荷错误后，记录会被标记为失败。工作流外部同步与其他消息统一使用 `MessageOutbox.MaxAttempts`。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `MessageOutbox.Enabled` | `true` | 是否注册发件箱后台投递服务。设为 `false` 时仍可写入发件箱，但不会由该服务投递。 |
| `MessageOutbox.MaxAttempts` | `10` | 单条消息最大投递次数，同时适用于工作流外部同步消息。小于 `1` 时按 `1` 处理。 |
| `MessageOutbox.BatchSize` | `50` | 每次轮询最多领取的待投递记录数。有效范围为 `1` 至 `200`。 |
| `MessageOutbox.PollingIntervalSeconds` | `5` | 发件箱轮询间隔，单位为秒；最小为 `1` 秒。 |
| `MessageOutbox.LeaseSeconds` | `600` | 领取记录后的处理租约时长，单位为秒；最小为 `30` 秒。租约过期的处理中记录可由其他工作实例重新领取。 |
| `MessageOutbox.BaseRetryDelaySeconds` | `5` | 首次重试的基础退避时间，单位为秒；最小为 `1` 秒。 |
| `MessageOutbox.MaxRetryDelaySeconds` | `3600` | 重试退避上限，单位为秒；实际值不会小于基础退避时间。 |

`MessageService` 只负责入箱；发件箱为每条投递记录生成防重键，并在实际发送时传给 `IMService` 或 `MailService`。`BusinessKey` 用于关联和查找业务，不参与防重。普通通知通常使用通知 `Key`，待办使用关联记录标识；仅图片 IM 由调用方传入简短业务键，例如“消息类型＋员工 UID＋日期”，不使用可能超过字段长度的完整图片路径。`BusinessKey` 最多保存 256 个字符，超过部分会被截断。

未显式传入入箱幂等键时，每次独立入箱会生成新键；同一发件箱记录重试时沿用原键。外部服务不可用或用户未关联所抛出的 `ExternalMessageUnavailableException` 会被标记为已完成并保留原因，不会重试；因此 `Sent` 不一定表示外部平台实际收到消息。

```jsonc
"MessageOutbox": {
  "Enabled": true,
  "MaxAttempts": 10,
  "BatchSize": 50,
  "PollingIntervalSeconds": 5,
  "LeaseSeconds": 600,
  "BaseRetryDelaySeconds": 5,
  "MaxRetryDelaySeconds": 3600
}
```

## 6. 文件、在线文档与对象存储

### 6.1 附件：`Annex`

| 配置项 | 说明 |
| --- | --- |
| `Annex.StorageType` | 附件存储类型标记，例如 `Folder`。 |
| `Annex.RootPath` | 本地附件根目录。必须已创建或允许应用进程创建，并授予读写权限。 |
| `Annex.MinIO.Endpoint` | MinIO 服务地址，通常是 `host:port`。 |
| `Annex.MinIO.AccessKey` / `SecretKey` | MinIO 访问凭据。 |
| `Annex.MinIO.Region` | MinIO Region，可按部署情况留空。 |
| `Annex.MinIO.SessionToken` | 临时凭据的会话令牌。 |
| `Annex.MinIO.SSL` | 是否通过 HTTPS 访问 MinIO。 |

当前服务注册逻辑始终注册 `FolderAnnexService`；`Annex.MinIO` 配置节存在时会额外注册 MinIO 客户端服务。也就是说，填写 `StorageType: "MinIO"` 本身不会自动把附件读写实现切换为对象存储，切换前应同时确认对应业务代码和附件服务实现。

### 6.2 WOPI / Office Online：`Wopi`

`Wopi.OfficeOnlineUrl` 存在且非空时才会注册 WOPI 服务和 Office Online Discovery 客户端。

| 配置项 | 说明 |
| --- | --- |
| `Wopi.OfficeOnlineUrl` | Office Online Server（OOS）地址。 |
| `Wopi.HostUrl` | 独立 WOPI Host 服务地址。 |
| `Wopi.Discovery.NetZone` | Office Discovery 网络区域，例如 `InternalHttp`。 |
| `Wopi.Discovery.RefreshInterval` | Discovery 文件刷新周期，例如 `12:00:00`。 |

Office Online Server 的部署说明见 `OfficeOnlineDeploy.md`。

## 7. AI 与向量检索

### 7.1 Ollama：`AIServices`

| 配置项 | 说明 |
| --- | --- |
| `AIServices.Ollama.Endpoint` | Ollama 服务根地址。代码会自动补充 OpenAI 兼容接口路径 `/v1`。 |
| `AIServices.Ollama.ModelId` | 聊天模型 ID，例如 `qwen2.5:7b`。 |
| `AIServices.OllamaEmbeddings.Endpoint` | Embedding 服务根地址。 |
| `AIServices.OllamaEmbeddings.ModelId` | 向量模型 ID，例如 `bge-m3`。 |

配置 `Ollama` 后会注册聊天客户端；配置 `OllamaEmbeddings` 后会注册向量生成器。使用向量检索时两者应至少满足实际业务所需的模型与服务可访问性。

### 7.2 Qdrant：`VectorStores`

| 配置项 | 说明 |
| --- | --- |
| `VectorStores.Qdrant.Host` | Qdrant 主机名或 IP。 |
| `VectorStores.Qdrant.Port` | Qdrant 服务端口；代码默认值为 `6333`，应按实际部署填写。 |
| `VectorStores.Qdrant.Https` | 是否启用 HTTPS。 |
| `VectorStores.Qdrant.ApiKey` | Qdrant API Key；启用鉴权时必须提供。 |

主站会以配置创建 Qdrant 客户端，并注册名为 `enterprise_docs` 的文档集合。启用该配置前，请确认 Qdrant 服务、Embedding 模型及网络访问均可用。

## 8. 数据库与缓存

### 8.1 主数据库：`ConnectionString`

| 配置项 | 说明 |
| --- | --- |
| `ConnectionString.ConnectionString` | 主数据库连接串，应用仓储和默认 OpenIddict 存储都会使用它。 |
| `ConnectionString.Dialect` | 数据库方言。支持的枚举包括 `Mssql`、`Mysql`、`Sqllite`、`Postgres` 和 `Firebase`。 |
| `ConnectionString.Slaves[]` | 可选从库列表，用于读写分离。 |
| `ConnectionString.Slaves[].ConnectionString` | 从库连接串。 |
| `ConnectionString.Slaves[].Weight` | 从库选择权重，必须为正数。 |
| `ConnectionString.Slaves[].Attach` | 加权轮询的初始累计值；通常设置为与 `Weight` 相同的正数。运行时会参与轮询计算。 |

```jsonc
"ConnectionString": {
  "ConnectionString": "Data Source=db.example.com;Initial Catalog=Eis;User ID=eis;Password=<secret>;Encrypt=True;TrustServerCertificate=False;",
  "Dialect": "Mssql",
  "Slaves": [
    {
      "ConnectionString": "Data Source=read-db.example.com;Initial Catalog=Eis;User ID=eis_read;Password=<secret>;Encrypt=True;TrustServerCertificate=False;",
      "Weight": 1,
      "Attach": 1
    }
  ]
}
```

### 8.2 Redis 二级缓存：`ConnectionStrings:Redis`

缓存注册代码通过 `GetConnectionString("Redis")` 读取 Redis。因此 Redis 必须位于 ASP.NET Core 标准的 **`ConnectionStrings`** 节点，而不是当前示例注释中的 `ConnectionString.Redis` 节点。

```jsonc
"ConnectionStrings": {
  "Redis": "redis.example.com:6379,password=<secret>,connectTimeout=5000,syncTimeout=5000,connectRetry=3,abortConnect=false"
}
```

对应的环境变量名称为：

```powershell
$env:ConnectionStrings__Redis = 'redis.example.com:6379,password=<secret>'
```

未配置 Redis 时，应用仍会注册 HybridCache，但不会添加 Redis 分布式缓存提供程序。

### 8.3 第三方数据库：`Thirdparty`

`Thirdparty` 下按名称维护外部系统数据库连接。例如 OA 模块会以 `EHR` 名称创建第三方连接。

| 配置项 | 说明 |
| --- | --- |
| `Thirdparty.EHR.ConnectionString` / `Dialect` | EHR 数据库连接及方言。 |
| `Thirdparty.RAG.ConnectionString` / `Dialect` | RAG 业务数据库连接及方言。 |
| `Thirdparty.Quartz.ConnectionString` / `Dialect` | Quartz 集群数据库连接，当前要求 `Dialect=Mssql`。实际节点名由 `QuartzCluster.ConnectionStringName` 指定；未启用集群时不读取。详见 [定时任务配置](#43-定时任务quartz)。 |

可按相同结构增加新的第三方系统名称；名称必须与业务代码调用 `CreateThirdpartyConnection("名称")` 时使用的名称一致。

## 9. 环境文件建议

`appsettings.Development.json` 适合只覆盖开发环境所需的低风险项，例如日志级别：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  }
}
```

建议的职责划分：

- `appsettings.json`：可提交的默认结构、非敏感默认值和注释示例。
- `appsettings.Development.json`：开发机专用地址、调试日志；含机密时不要提交。
- `appsettings.Production.json`：生产环境非机密差异配置。
- 环境变量或密钥库：密码、证书密码、连接串、API Key、`AppSecret` 和令牌。

## 10. 上线前检查清单

- [ ] `App:ExternalHostUrl` 为实际可访问的 HTTPS 根地址，并已在第三方平台登记回调地址。
- [ ] 主数据库连接、方言、账户权限及从库连接均验证可用。
- [ ] 已明确各实例的 `Quartz.Enabled`；启用集群时，三方连接、表结构、共享名称、节点时钟和任务依赖已核对，并完成双节点验证。不同业务库使用不同集群名称。
- [ ] `OpenIddict` 的生产证书、颁发者地址和数据库迁移策略已确认。
- [ ] 附件根目录可读写；使用 MinIO 时已验证凭据、TLS 和业务实现。
- [ ] LibreOffice 路径有效，且服务账户具备执行权限。
- [ ] `MailKit`、管理员邮箱、短信、电子签章和 Seq 等外部服务已分别验证连通性。
- [ ] 已根据外部服务稳定性确认 `MessageOutbox` 的投递重试次数、轮询间隔与租约时长；该重试次数同时适用于工作流外部同步。
- [ ] 已确认 `MessageOutbox.Enabled` 的部署值；关闭投递服务时有其他方式处理积压的发件箱记录。
- [ ] Ollama、Qdrant 及所选模型已部署，并按需限制网络访问。
- [ ] 所有密码、密钥、Token、证书密码和生产连接串已从可提交配置中移除。

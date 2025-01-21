# 网站
* 管理内容系统的各个网站
# 栏目
* 网站上的模块，一般指导航菜单。
# 模板
* 用于生成各个栏目动态内容。
* 模板引擎[dotliquid](https://github.com/dotliquid/dotliquid)
## 封皮模板（首页面模板）
* 一般指网站首页，或栏目首页，包含多栏目列表内容。
* 模型
> Title：标题--string
> KeyWords: 关键字--string
> Desc: 描述--string
> Articles: 栏目文章列表--IEnumerable<model>

***
Articles:文章 model
> Id： 键--string
> Title：标题--string
> ArtDesc:文章描述--string
> PublishDate:发布日期--string
> RecommendImage:推荐图--string
> RecommendBackImage: 推荐图背景图--string
> PublishUrl: 详情页链接--string
> websitePath: 首页链接--string
> channelName: 栏目名称--string
> Channel: 栏目编码--string



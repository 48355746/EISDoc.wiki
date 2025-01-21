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
1. Title：标题--string
1. KeyWords: 关键字--string
1. Desc: 描述--string
1. Articles: 栏目文章列表--IEnumerable<model>

***
Articles:文章 model
1. Id： 键--string
1. Title：标题--string
1. ArtDesc:文章描述--string
1. PublishDate:发布日期--string
1. RecommendImage:推荐图--string
1. RecommendBackImage: 推荐图背景图--string
1. PublishUrl: 详情页链接--string
1. websitePath: 首页链接--string
1. channelName: 栏目名称--string
1. Channel: 栏目编码--string
* 样例，根据栏目编码过滤文章，展示栏目前10条文章列表
```
        <ul class="clearfix swiper-wrapper">
            {% assign News = Articles | where: "Channel", "0103" %}
            {%for item in News limit:10 %}
                <li class="swiper-slide wow">
                    <a href="{{item.PublishUrl}}" title="{{item.Title}}">
                    <p class="tiothumb">
                        <img src="{{item.RecommendImage}}" alt="{{item.Title}}" />
                    </p>
                    <div class="tioinfor">
                        <p class="text">{{item.Title}}</p>
                        <span class="date">{{item.PublishDate}}</span>
                    </div>
                    </a>
                </li>
            {%endfor%}           
        </ul>
```



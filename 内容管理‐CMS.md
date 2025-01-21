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
1. Articles: 栏目文章列表--IEnumerable: Article

***
Article:文章 model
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
## 列表模板
* 一般指单个栏目的文章列表，会包含分页。
* 模型
1. Title：标题--string
1. KeyWords: 关键字--string
1. Desc: 描述--string
1. Articles：文章列表--IEnumerable Article
1. CurrIndex:当前页索引--int
1. Pagers：分页模型--IEnumerable

***
Article 文章--model
1. Id： 键--string
1. Title：标题--string
1. ArtDesc:文章描述--string
1. Author：作者--string
1. PublishDate:发布日期--string
1. RecommendImage:推荐图--string
1. PublishUrl: 详情页链接--string
1. websitePath: 首页链接--string

***
Pager 分页--model
1. PageIndex：分页索引--int
1. PageUrl：页面链接--string

* 样例：展示栏目文章列表加分页。
```
  <div class="newscenter-list commonweb">
    <ul class="clearfix">
    {%for item in Articles %}
        <li class="col-sm-4">
        <a href="{{item.PublishUrl}}" title="{{item.Title}}">
          <p class="news-img">
            <img src="{{item.RecommendImage}}" alt="{{item.Title}}" />
          </p>
          <div class="news-text">
            <h3 class="name">{{item.Title}}</h3>
            <p class="desc">
              {{item.ArtDesc}}
            </p>
            <span class="date">{{item.PublishDate}}</span>
          </div>
        </a>
      </li>
    {%endfor%}    
    </ul>
  </div>
  <div class="commonweb padtbb">
    <div class="pages">
      <ul>
    {%for pager in Pagers %}
        {% if pager.PageIndex == CurrIndex %}
            <li class='thisclass'><span>{{pager.PageIndex}}</span></li>
        {%else%}
            <li><a href="{{pager.PageUrl}}">{{pager.PageIndex}}</a></li>
        {%endif%}
    {%endfor%}
      </ul>
    </div>
  </div> 

```
## 内容详情模板
* 一般指具体页面，比如新闻详情页。此模板不针对具体页面，是根据发布的文章生成。

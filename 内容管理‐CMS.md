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
* 一般指具体页面，比如新闻详情页。根据发布的文章生成。
* 还可以作为栏目封皮页，内容非来自文章，一般都是写死的不易修改的内容，比如联系我们页面。此页面模型仅包含（Title,KeyWords,Desc）
* 模型
1. Title：标题--string
1. KeyWords: 关键字--string
1. Desc: 描述--string
1. RecommendImage：推荐图--string
1. RecommendBackImage:推荐图背景图--string
1. Author:作者--string
1. PublishDate:发布日期--string
1. Content:文章内容--string html
1. ChannelUrl：本栏目地址--string 用于回列表页
1. websitePath：网站首页地址--string 回首页
1. Channel:栏目编码--string
1. Articles：文章列表--IEnumerable Article 用于展示最近文章列表

***
Article 文章模型
1. FileName:文件名--string.例：1.html，用于跳转。
1. Title：标题--string
1. RecommendImage：推荐图--string
1. PublishDate:发布日期--string
* 样例,展示文章内容
```
 <div class="newscenter-detail commonweb padtb">
    <div class="news-detail-title">
      <h2 class="font24">{{Title}}</h2>
      <span class="date font22">{{PublishDate}}</span>
    </div>
    <div class="news-datail-content padtb">
        {{Content}}
    </div>
  </div>
```
## 部分模板
* 用于设计页面公共部分，比如header和footer
* 无模型，主要用于其他模板的引用
* 模板内容
```
      <div class="footer">
        <p>
          <img src="">
        </p>
        <p class="telnum">Copyright &copy;  版权所有</p>
        <p>
          <a href="" target="_blank" rel="nofollow">备案号码</a>
          | <a class="wjba" href="" rel="noreferrer" target="_blank">公网安备号</a>
        </p>
      </div>
```
* 使用样例：header和footer为模板名称
```
 {% partial header %}
 {% partial footer %}

```
# 页面
* 建网站页面，属性包含：栏目，页面名称，英文名称（具体生成的页面名称），页面类型，模板（根据模板生成页面）等。
网站的栏目页面就是根据这些来生成。

# 内容样式
* 根据内容分类，定义不同文章的样式。因为一个网站不仅仅有新闻，可能还有多种不同类型的内容，需要不同的模板。
# 发布文章
* 添加文章，发布文章生成相应静态页面。
* 文章包含属性
1. 所属栏目
1. 内容样式（样式会对应模板）
1. 文章概述
1. 关键字
1. 作者
1. 发布日期
1. 推荐图
1. 推荐背景图
1. 内容---html
1. 定时发布时间（用于定时自动发布）





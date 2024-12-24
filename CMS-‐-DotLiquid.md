# C#调用
```
加载html模板：  
Template template = Template.Parse("hi {{name}}"); // Parses and compiles the template

渲染model内容，没有model可以直接渲染：  
template.Render(Hash.FromAnonymousObject(new { name = "tobi" })); // => "hi tobi"
```
## 自定义标签
继承：DotLiquid.Tag，编写自定义标签
```
示例：
public class Random : DotLiquid.Tag
{
	private int _max;

	public override void Initialize(string tagName, string markup, List<string> tokens)
	{
		base.Initialize(tagName, markup, tokens);
		_max = Convert.ToInt32(markup);
	}
		
	public override void Render(Context context, TextWriter result)
	{
		result.Write(new Random().Next(_max).ToString());
	}
}
```
调用：
Template.RegisterTag<T>("自定义调用名称")
```
示例
Template.RegisterTag<Random>("random");
Template template = Template.Parse(" {% random 5 %}");
template.Render(); // => "3"
```

# Liquid
**以下使用Model：**
```
var m1 = new { category="Category1",name = "John", age = 30 };  
var m2 = new { category ="Category2", name = "Mary", age = 25 };  
var m3 = new { category ="Category3", name = "Tom", age = 40 };  
var m4 = new { category ="Category1", name = "Jane", age = 35 };  
var m5 = new { category ="Category2", name = "Mike", age = 28 };  
var list = new List<dynamic> { m1, m2, m3,m4,m5 };  
var Model = new { people = list, author = "John1", pageCount=2 };  
```
## 对象
```
显示包含在对象中的内容，用双大括号括起来：{{ and }}  
示例：  
{{ author }}  
输出：  
John1  
```
## 标签
```
标签为模板创建逻辑和控制流。呈现模板时，花括号百分比分隔符{% and %}及其周围的文本不会产生任何可见的输出。这使您可以分配变量并创建条件或循环，而无需在页面上显示任何Liquid逻辑。  
示例1：  
{% if author == " John1" %}  
  Hello {{ author }}  
{% endif %}  
输出：  
Hello John1  

示例2：  
{%for person in people %}  
Name: {{person.name}}, Age: {{person.age}}  
{%endfor%}  
输出：  
Name: John, Age: 30  Name: Mary, Age: 25  Name: Tom, Age: 40  Name: Jane, Age: 35  Name: Mike, Age: 28  
```
## 变量
```
创建变量，并不会显示到输出内容中，使用：assign  
示例：  
{% assign my_variable = "tomato" %}  
{{ my_variable }}  
输出：  
tomato  
```
## 数据过滤

### where
```
根据数组中某一列的值进行过滤  
示例：  
{% assign my_array = people | where: "category", "Category1"%}  
{% for person in my_array %}  
Name: {{person.name}}, Age: {{person.age}}  
{% endfor %}  
输出：  
Name: John, Age: 30  
Name: Jane, Age: 35  
```
### first
```
获取数据中的第一行数据  
示例：  
{% assign my_array = people | first %}  
Name: {{my_array.name}}, Age: {{my_array.age}}  
输出：  
Name: John, Age: 30  
```
### limit
```
循环中输出指定条数的数据  
示例：  
{% for person in people limit:2 %}  
Name: {{person.name}}, Age: {{person.age}}  
{% endfor %}  
输出：  
Name: John, Age: 30  
Name: Mary, Age: 25  
```

# CMS  
## head公共内容  
每个页面head中的title、keywords、description标签，需要根据当前页面的实际内容进行填写，页面配置的时候就，要将这三个参数作为变量放到模型中传到前端。  
```
<head>
  ...
  <title>{{Title}}</title>
  <meta name="keywords" content="{{KeyWords}}" />
  <meta name="description" content="{{Desc}}" />
  ...
</head>
```

## body引用公共header、footer模板  
为了方便进行模板修改，页面body中的header和footer单独作为模板，加入每个页面中。  
```
引用方法：
<body>
{% partial header %}<!--header为模板名称-->
...
...
{% partial footer %}<!--footer为模板名称-->
</body>
```

## 首页
首页中新闻资讯和技术服务使用Liquid配置的方式实现。后端传入文章列表，使用Liquid筛选数据配置。  

### 新闻资讯：  
```
<div class="indxNews-wraper ">
      <div class="inxnews-list">
        <ul class="clearfix swiper-wrapper">
            {% assign News = Articles | where: "Channel", "0103" %} <!--后端传入的模型中Articles为文章列表，根据栏目分类代码0103进行数据筛选-->
            {%for item in News limit:10 %} <!--选取其中前10条数据，遍历-->
                <li class="swiper-slide wow">
                    <a href="{{item.PublishUrl}}" title="{{item.Title}}"> <!--链接、标题-->
                    <p class="tiothumb">
                        <img src="{{item.RecommendImage}}" alt="{{item.Title}}" /> <!--缩略图、标题-->
                    </p>
                    <div class="tioinfor">
                        <p class="text">{{item.Title}}</p> <!--标题-->
                        <span class="date">{{item.PublishDate}}</span> <!--发布时间-->
                    </div>
                    </a>
                </li>
            {%endfor%} <!--遍历结束-->
           
        </ul>
      </div>
      <a href="javascript:;" class="index-btn index-prev"></a>
      <a href="javascript:;" class="index-btn index-next"></a>
    </div>
```
### 技术服务
```
<div class="indxProduct commonweb padtb">
    <div class="index-text center wow fadeInDown">
      <h2 class="cn font42 fontbold">技术服务</h2>
      <h3 class="en font24 ">TECHNICAL AERVICE</h3>
    </div>
    <div class="inxprod-list padtb">
      <ul class="clearfix">
        {% assign Tach = Articles | where: "Channel", "0106" %} <!--后端传入的模型中Articles为文章列表，根据栏目分类代码0106进行数据筛选-->
        {%for item in Tach %}
            <li class="col-sm-6 col-md-3 wow fadeInLeft">
                <a href="{{item.PublishUrl}}"> <!--链接-->
                    <p class="imgbox">
                    <img src="{{item.RecommendBackImage}}" alt="{{item.Title}}" /> <!--背景图、文章标题-->
                    </p>
                    <div class="inxpro-img">
                    <img src="{{item.RecommendImage}}" alt="{{item.Title}}" /> <!--推荐图、文章标题-->
                    </div>
                    <div class="inxpro-text">
                    <h3 class="font18">{{item.Title}}</h3> <!--文章标题-->
                    </div>
                </a>
            </li>
        {%endfor%}
      </ul>
    </div>
```
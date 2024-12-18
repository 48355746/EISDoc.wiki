# C#调用

加载html模板：<br>
Template template = Template.Parse("hi {{name}}"); // Parses and compiles the template

渲染model内容，没有model可以直接渲染：<br>
template.Render(Hash.FromAnonymousObject(new { name = "tobi" })); // => "hi tobi"

# Liquid
**以下使用Model：**
var m1 = new { category="Category1",name = "John", age = 30 };<br>
var m2 = new { category ="Category2", name = "Mary", age = 25 };<br>
var m3 = new { category ="Category3", name = "Tom", age = 40 };<br>
var m4 = new { category ="Category1", name = "Jane", age = 35 };<br>
var m5 = new { category ="Category2", name = "Mike", age = 28 };<br>
var list = new List<dynamic> { m1, m2, m3,m4,m5 };<br>
var Model = new { people = list, author = "John1", pageCount=2 };<br>

## 对象
显示包含在对象中的内容，用双大括号括起来：{{ and }}<br>
示例：<br>
{{ author }}<br>
输出：<br>
John1<br>

## 标签
标签为模板创建逻辑和控制流。呈现模板时，花括号百分比分隔符{% and %}及其周围的文本不会产生任何可见的输出。这使您可以分配变量并创建条件或循环，而无需在页面上显示任何Liquid逻辑。<br>
示例1：<br>
{% if author == " John1" %}<br>
  Hello {{ author }}!<br>
{% endif %}<br>
输出：<br>
Hello John1<br>

示例2：<br>
{%for person in people %}<br>
Name: {{person.name}}, Age: {{person.age}}<br>
{%endfor%}<br>
输出：<br>
Name: John, Age: 30  Name: Mary, Age: 25  Name: Tom, Age: 40  Name: Jane, Age: 35  Name: Mike, Age: 28<br>

## 变量
创建变量，并不会显示到输出内容中，使用：assign<br>
示例：<br>
{% assign my_variable = "tomato" %}<br>
{{ my_variable }}<br>
输出：<br>
tomato<br>

## 数据过滤

### where
根据数组中某一列的值进行过滤<br>
示例：<br>
{% assign my_array = people | where: "category", "Category1"%}<br>
{% for person in my_array %}<br>
Name: {{person.name}}, Age: {{person.age}} <br>
{% endfor %}<br>
输出：<br>
Name: John, Age: 30<br>
Name: Jane, Age: 35<br>

### first
获取数据中的第一行数据<br>
示例：<br>
{% assign my_array = people | first %}<br>
Name: {{my_array.name}}, Age: {{my_array.age}}<br>
输出：<br>
Name: John, Age: 30<br>

### limit
循环中输出指定条数的数据<br>
示例：<br>
{% for person in people limit:2 %}<br>
Name: {{person.name}}, Age: {{person.age}}<br>
{% endfor %}<br>
输出：<br>
Name: John, Age: 30<br>
Name: Mary, Age: 25<br>


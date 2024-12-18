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

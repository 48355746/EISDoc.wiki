# C#调用

加载html模板

Template template = Template.Parse("hi {{name}}"); // Parses and compiles the template

渲染model内容，没有model可以直接渲染

template.Render(Hash.FromAnonymousObject(new { name = "tobi" })); // => "hi tobi"

# Liquid
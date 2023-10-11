# 场景
针对标准表单和表格控件进行js干预时，将使用到js注入。
例如：js控制表单中字段只读，隐藏，计算。表格中列的隐藏，显示等。
# 命名
表名小写.js （新增，编辑注入）。
表名小写-view.js （只读注入）。
```
crmsubproductgift.js
fdbizcontract-view.js
```
# js文件放置路径
表单注入js放置文件夹路径：\wwwroot\Scripts\PluginForm

表格注入js访问文件夹路径: \wwwroot\Scripts\PluginGrid
# 使用
## 表单
全局变量：$frm ,表单jquery对象

```
//根据ID获取表单控件。
var $isApplyGift = $frm.find('#IsApplyGift');
//控件内容change事件
$isApplyGift.on("change", function () {
    //todo
});
//表单提交前校验事件，false不通过，true 通过。
$frm.onFormBeforeValideEvent(function (obj, data) {
    var isApplyGift = $isApplyGift.prop("checked");
    if (isApplyGift) {
        var rows = $gridProductGift.records();
        if (rows == 0) {
            $.warningMsg("请添加赠品信息!");
            return false;
        }
    }
    return true;
})
//表单加载完事件，设置默认值，设置控件显示隐藏等。
$frm.onFormLoadedEvent(function (obj, fs) {
    
});
```
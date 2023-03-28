#  隐藏表单中的控件
```
$("#CtrlId").hideCell()
```
# 显示表单中控件
```
$*("#CtrlId").showCell()
```

# 设置不可编辑
```
$("#CtrlId").disabled()
```
# 取消不可编辑
```
$("#CtrlId").undisabled()
```
# 设置只读
```
$("#CtrlId").readonly();
```
# 取消只读
```
$("#CtrlId").unreadonly();
```
# 添加必填校验规则
```
$("#CtrlId").addRequiredRule("此控件必填");
```
# 触发某字段校验
```
$("#frm-bill").validate().element($("#OurCompany"));
```
# 移除校验规则
```
$("#CtrlId").removeValidationRule();
```


***
# 单据操作常用事件
## billOnBeforeSubmitEvent 提交前校验事件，常用于校验单据。false 不通过。
```
$(document).off("billOnBeforeSubmitEvent").on("billOnBeforeSubmitEvent", function () {
    return checkAmount();
})
```

## billOnShowEvent 单据弹出后事件，常用于初始化。

```
$(document).off("billOnShowEvent").on("billOnShowEvent", function () {
    setSubGridValid();
})
```
# typeahead 提前输入，自动完成控件
```
    /**
     * 自动完成控件，提前输入。
     * 参数：tn 表，cn 列，filters 过滤条件
     * */
    $.fn.typeahead = function (tn, cn, filters) {
        try {
            $(this).bs_typeahead({
                source: function (query, callback) {
                    $.ajaxPost("/basis/api/core/typeahead",
                        {
                            entity: tn,
                            colName: cn,
                            query: query,
                            filters: filters
                        }, function (data) {
                            callback(data);
                        })
                },
                updater: function (item) {
                    //when an item is selected from dropdown menu, focus back to input element
                    $(this).focus();
                    return item;
                }
            });
        } catch (e) { }
    }
```
使用
```
$('#Field').typeahead("TableName", "ColName", { "groupOp": "AND", "rules": [{ "field": "TableName", "op": "eq", "data": tn }] });
```
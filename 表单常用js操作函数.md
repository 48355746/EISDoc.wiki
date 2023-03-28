#  隐藏表单中的控件
```
$("#CtrlId").hideCell()
```
# 显示表单中控件
```
$*("#CtrlId").showCell()
```
# 隐藏jqgrid列
```
$("#jqgridId").hideGridCol("colName1","colName2",...)
```
# 显示jqgrid列
```
$("#jqgridId").showGridCol("colName1","colName2",...)
```
# 获取jqgrid所有rowid
```
$("#jqgridId").getAllRowids();
```
# 获取jqgrid的行号
```
$("#jqgridId").getRowNum(rowid);
```
# 获取jqgrid的总记录数
```
$("#jqgridId").records()
```
# 求jqgrid某列的合计
```
var sums= $("#grid-tmtravelbudget").sum("col1", "col2",...)
```
返回值：sums.col1,sums.col2;
# 获取jqgrid单元格值
```
$("#jqgridId").getCellValue(rowid,colName,isRef)
```
1. rowid行id，
1. colName列名，
1. isRef是否为参照true是，false不是
# 设置jqgrid单元格值
```
$("#jqgridId").setCellValue(rowid,colName,colValue)
```
1. rowid行id，
1. colName列名，
1. colVaule值：参照值格式{refId:"",refName:""},普通值value
# 隐藏子表(gridid不带grid-)
```
$.hideSubTable("gridid")
```
# 显示子表(gridid不带grid-)
```
$.showSubTable("gridId")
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
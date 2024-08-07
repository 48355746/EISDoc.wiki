# typeahead 提前输入，自动完成控件
* 参数：tn 实体，cn实体属性，filters 过滤条件
```
$.fn.typeahead = function (tn, cn, filters) {}
//demo
$('#Field').typeahead("TableName", "ColName",
 { "groupOp": "AND", "rules": [{ "field": "TableName", "op": "eq", "data": tn }] });
```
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
# 添加校验规则
```
//必填规则 message提示消息
$("#CtrlId").addRequiredRule(message);
//附件必上传规则 uid附件值，message提示消息
$("#CtrlId").addFileRequiredRule(uid,message);
//大于规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addGtRule(obj, message);
//大于等于规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addGeRule(obj, message);
//小于规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addLtRule(obj, message);
//小于等于规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addLeRule(obj, message);
//大于日期规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addGtDateRule(obj, message);
//大于等于日期规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addGeDateRule(obj, message);
//小于日期规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addLtDateRule(obj, message);
//小于等于规则 obj控件('#CtrlId')或值(1)，message提示消息
$("#CtrlId").addLeDateRule(obj, message);
//相等校验规则，targetId 目标控件 ('#CtrlId')，message 提示消息
$("#CtrlId").addEqualToRule(targetId,message);
//拼音规则
$("#CtrlId").addPinYinRule();
//数据库表名，字段名称规则
$("#CtrlId").addDbNameRule();

```
# 触发某字段校验
```
$("#frm-bill").validate().element($("#OurCompany"));
```
# 移除校验规则,ruleName规则名称，为空会清除所有规则。
```
$("#CtrlId").removeValidationRule(ruleName);
```
# 控件错误消息
```
//提示错误消息
$("#CtrlId").showErrorMsg(message);
//移除错误消息
$("#CtrlId").removeErrorMsg();

```

***
# 表单方法
## 校验表单 
```
//通过返回true，失败返回false,会提示校验警告
$("#formid").validateForm();
```
## 收集表单数据（包括主数据和子集数据）
```
$("#formid").collectionFromData();
```
## 仅收集表单数据
```
$("#formid").getFormData();
```
## 仅收集子集数据
```
$("#formid").getChildGridData();
```
## 暂存，不启用校验
```
$("#formid").temporarySave(afterSaveCallback);
//afterSaveCallback 保存后回调函数，参数 rv{msg,data}
```
## 保存
```
$("#formid").formSave(beforeSaveCallback, afterSaveCallback, allowTip);
//参数：beforeSaveCallback 保存前回调，afterSaveCallback 保存后回调，参数为表单数据。
//allowTip 允许出现提示信息。false不允许出现提示信息，默认为允许。当前两个参数为boolean类型时，将赋值给allowTip

```
***
# 单据操作常用事件
## 表单加载完成事件，包括子表也加载完成
```
    /**
     * 表单加载完成事件，包括子表也加载完成
     * @param {any} callback 参数obj，fs表单状态add edit view
     * @returns
     */
    $.fn.onFormLoadedEvent = function (callback) {
        return $(this).off("formLoadedEvent").on("formLoadedEvent", function (obj, fs) {
            return callback && callback(obj, fs);
        })
    }

```
## formBeforeValideEvent 提交前校验事件，常用于校验单据。false 不通过。
```
//触发
 var chkevent = $frm.triggerHandler("formBeforeValideEvent", [$frm.getFormData()]);
 if (chkevent === false) {
     return false;
 };//参数表单数据
//定义
    $.fn.onFormBeforeValideEvent = function (callback) {
        return $(this).off("formBeforeValideEvent").on("formBeforeValideEvent", function (obj, data) {
            return callback && callback(obj, data);
        })
    }
//调用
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
```

## billOnShowEvent 单据弹出后事件，常用于初始化。

```
$(document).off("billOnShowEvent").on("billOnShowEvent", function () {
    setSubGridValid();
})
```
## 审批时，可编辑单据读取只读单据时，需要的事件
```
$("#frm-bill-edit").triggerHandler("approvalViewFormLoadedEvent", [jsonData]);
//调用
$frm.off("approvalViewFormLoadedEvent").on("approvalViewFormLoadedEvent",function(frmJsonData){
  //frmJsonData 为只读表单数据
});
```
## 审批前校验事件，如果返回false，则不进行审批。
```
//触发
 var appResult = $(document).triggerHandler('billOnApprovalEvent', [dialog]);
 if (appResult === false) {
     return;
 }
//定义
$(document).off("billOnApprovalEvent").on("billOnApprovalEvent", function () {
    //todo
return true;//or false,false将不进行审批。
})
```
## select2 隐藏某些option
```
//state属性id为option value，text为option text
//templateResult方法，返回null，option会隐藏。
        $reasonDetail.select2({
            width: '100%',
            templateResult: function (state) {
               var typeReg = RegExp("^(02|03)");
               if (typeReg.test(state.id)) {
                   return null;//不显示
                }
                return state.text;
            }
        });
```
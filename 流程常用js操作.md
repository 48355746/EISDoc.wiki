```
$.extend({ workflow: {} });
$.extend($.workflow, {
...
})
```
# 提交单据
```
$.workflow.showSubmitApplyBill(title,billTable,transferFields, formModel, oper, submitedCallback);
//参数说明
title:窗口标题
billTable:业务表名
transferFields:流转条件所需字段
formModel：表单模型
oper：操作按钮['view','save','submit']，view 查看审批人，save 暂存，submit提交单据
```

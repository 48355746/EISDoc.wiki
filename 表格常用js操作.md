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
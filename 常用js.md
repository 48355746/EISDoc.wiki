* 隐藏表单中的控件
`$("#CtrlId").hideCell()`
* 显示表单中控件
`$("#CtrlId").showCell()`
* 隐藏jqgrid列
`$("#jqgridId").hideGridCol("colName1","colName2",...)`
* 显示jqgrid列
`$("#jqgridId").showGridCol("colName1","colName2",...)`
* 获取jqgrid的总记录数
`$("#jqgridId").records()`
* 求jqgrid某列的合计
`$("#jqgridId").sum(colName1)`
* 获取jqgrid单元格值，rowid行id，colName列名，isRef是否为参照true是，false不是
`$("#jqgridId").getCellValue(1,colName,true)`
* 设置jqgrid单元格值，rowid行id，colName列名，colVaule值：参照值格式{refId:"",refName:""},普通值value
`$("#jqgridId").setCellValue(1,colName,colValue)`

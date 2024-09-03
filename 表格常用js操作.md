# 隐藏jqgrid列
```
$("#jqgridId").hideGridCol("colName1","colName2",...)
```
# 显示jqgrid列
```
$("#jqgridId").showGridCol("colName1","colName2",...)
```
# 调整列宽度
```
$("#jqgridId").resizeColumn(colName, newWidth);
//demo
$('#grid-unclaimed').resizeColumn('oper', 80);
```
# 设置行样式
```
//定义
$.fn.setRowStyle= function(rowid, className){}
//参数
rowid 行id
className css，包含项（ui-state-warning,ui-state-success,ui-state-info,ui-state-danger）
//demo
$('#grid-completed').setRowStyle(rd.id, 'ui-state-danger');
```
# 获取设置jqgrid参数
```
* 获取参数*
$("#grid").getGridParam(paramName);
//demo
$("#grid").getGridParam("postData");
$("#grid").getGridParam("editUrl");
$("#grid").getGridParam("selrow");
* 设置参数
$("#grid").setGridParam({paramName:paramValue});
//demo
$("#grid").setGridParam({ datatype: 'json' });
$("#grid").setGridParam({ initData: initData });
```
# 获取jqgrid所有rowid
```
$("#jqgridId").getAllRowids();
//或
$("#jqgridId").getDataIDs();
```
# 获取jqgrid的行号
```
$("#jqgridId").getRowNum(rowid);
或
$("#jqgridId").getInd(rowid);
```
# 客户端移除所有行
```
$("#jqgridId").removeAllRows();
```
# 删除所有行
```
$("#jqgridId").deleteAllRows();
```
# 删除选中行
```
$("#jqgridId").deleteSelectedRows();
```
# 获取jqgrid的总记录数
```
$("#jqgridId").records()
```
# 获取行数据
```
//多选
$("#jqgridId").getSelectedRows();
//单选
$("#jqgridId").getSelectedRow();
//所有行
$("#jqgridId").getAllRows();
```
# 设置行选中
```
$("#jqgridId").setSelection(rowid);
```
# 刷新数据，保留所有条件
```
//不改变当前页
$("#jqgridId").refresh();
```
# 根据条件重新加载数据,替换全局条件
```
//重新load第一页
var filters = { "groupOp": "AND", rules: [{ "field": "RoleUid", "op": "eq", "data": roleid }, { "field": "MenuUid", "op": "eq", "data": menuid }, { "field": "GridId", "op": "eq", "data": gridid }] };
$("#jqgridId").reload(filters);
```
# 根据条件过滤数据，保留全局条件
```
var filters = { "groupOp": "AND", rules: [{ "field": "RoleUid", "op": "eq", "data": roleid }, { "field": "MenuUid", "op": "eq", "data": menuid }, { "field": "GridId", "op": "eq", "data": gridid }] };
$("#jqgridId").search(filters);
```
# 求jqgrid某列的合计
```
var sums= $("#grid-tmtravelbudget").sum("col1", "col2",...)
```
返回值：sums.col1,sums.col2;
# 添加行
```
//参数
initdata:数据，useDefValues：应用默认值
$("#gridid").addRow({ initdata: rowdata, useDefValues: false });

```
# 批量编辑保存取消
```
$("#grid").batchEdit();
$("#grid").batchSave();
$("#grid").batchCancel();
```
# 默认值设置，用于新增表单的初始值
```
var initData={fieldName:fieldValue}
$("#gridid").setInitData(initData);
//demo
$("#grid-jobtitle").setInitData({ "JobGroup": grpUid, "JobGroupMC": grpName, "JobGroupGrade": selUid, "JobGroupGradeMC": jobGradeName });
```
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
# 添加jqgrid页脚工具栏按钮
```
//函数定义
$.fn.addPagerButton = function (position, caption, title,id, icons, callback){}
//参数
position(first,last) 按钮位置，caption 名称，title 提示信息,icons 图标，callback 按钮函数
//demo   
$("#grid-bill").addPagerButton('last', '', '交接详情', 'jjdetail', 'ace-icon fa fa-info', function () {
        

});
```
# 格式化操作列按钮
```
//operColFormatCallback 操作列格式化（rowdata，id）,otherColFormatCallback其他列格式化回调函数，参数同上
initOperColumnMenu: function(operColFormatCallback, otherColFormatCallback) 
//demo
        $('#grid-todo').initOperColumnMenu(function (rd) {
            var linkMenu = "";
            linkMenu += "<ul class=\"list-inline\">";
            linkMenu += "	<li><a href=\"javascript:;\" onclick=\"onApproval('" + rd.fid + "')\" title=\"审批\"><i class=\"ace-icon fa fa-legal bigger-110\"><\/i> 审批<\/a><\/li>";
            linkMenu += "<\/ul>";
            return linkMenu;
        })
```
# 格式化行数据
```
//callback参数rowdata
formatRowData: function (callback){}
//demo
        $('#grid-project').formatRowData(function (rd) {
            if (rd.prjStatus == "1") {
                // 进行中 info
                $("#grid-project #" + rd.id).find('td[aria-describedby=grid-project_prjStatus]').wrapInner("<span class=\"label label-info \">");
            } else if (rd.prjStatus == "2") {
                // 完成为绿色
                $("#grid-project #" + rd.id).find('td[aria-describedby=grid-project_prjStatus]').wrapInner("<span class=\"label label-success\">");
            } else {
                // 放弃为灰色
                $("#grid-project #" + rd.id).find('td[aria-describedby=grid-project_prjStatus]').wrapInner("<span class=\"label label-muted\">");
            }
        })
```
# 遍历行
```
//callback 参数(rowdata,rowid)
 eachRow: function (callback){}
//demo
        $('#grid-completed').eachRow(function (rowdata,rowid) {
            if (rowdata.executeStatus === 'Completed') {
            } else if (rowdata.executeStatus === 'Terminated') {
                $('#grid-completed').setRowStyle(rowid, 'ui-state-danger');
            }
        })
```
***
# jqGridLoadComplete 数据加载完事件
```
$("#grid-id").off("jqGridLoadComplete").on("jqGridLoadComplete", function () {
    //合计
    summaryGrid();
});
```
# jqGridInlineBeforeAddRow 行编辑模式下 行添加之前事件
* 常用于校验，是否满足添加行的条件,return false 不再向下执行。
```
$("#gridid").off("jqGridInlineBeforeAddRow").on("jqGridInlineBeforeAddRow", function () {
        var supplier = $("#frm-bill #Supplier").val();
        if (!supplier) {
            $.warningMsg("主单据【供应商】必须先指定!");
            $("#frm-bill").validate().element($("#Supplier"));
            return false;
        }
        return true;
    })
```
# jqGridInlineEditRow 行编辑模式下 行编辑事件
* 参数 rowid 行id，o 选项 o.extraparam.oper：add edit，行操作符

```
$("#gridid").off("jqGridInlineEditRow").on("jqGridInlineEditRow", function (obj, rowid, o) {
        var supplier = $("#frm-bill #Supplier").val();
        var supplierMC = $("#frm-bill #SupplierMC").val();
        //设置供应商、金额、折合核算金额为只读状态
        $("#grid-fdsubcontractinfo #" + rowid + "_supplier input").disabled();
        $("#grid-fdsubcontractinfo #" + rowid + "_amount").disabled();
        $("#grid-fdsubcontractinfo #" + rowid + "_rMBAmount").disabled();
        $("#grid-fdsubcontractinfo").setCellValue(rowid, "supplier", { refId: supplier, refName: supplierMC });
    });
```
# jqGridAfterDeleteRow 行删除事件

```
$("#gridid").off("jqGridAfterDeleteRow ").on("jqGridAfterDeleteRow ", function (obj, rowid) {
            callback && callback(obj, rowid);
        });
```

***
# 事件注册
```
 /**
     * jqGrid 注册加载完成后事件Event,常用于处理数据，在onGridCompleteEvent后触发
     * @param {any} callback 调用函数 参数：(obj,data)
     * @returns
     */
    onLoadCompleteEvent: function (callback) {
        return $(this).off("jqGridLoadComplete").on("jqGridLoadComplete", function (obj, data) {
            callback && callback(obj, data);
        });
    },
    /**
     * jqGrid 注册加载完成和表格数据被填充后事件Event,常用于处理数据和表格样式，在 onLoadCompleteEvent前触发
     * @param {any} callback
     * @returns
     */
    onGridCompleteEvent: function (callback) {
        return $(this).off("jqGridGridComplete").on("jqGridGridComplete", callback);
    },
    /**
     * jqGrid 注册行内编辑增加行之前事件Event,常用于判断是否可以新增行
     * @param {any} callback 时间函数，返回值bool,true可以新增，false阻止新增
     * @returns
     */
    onInlineBeforeAddRowEvent: function (callback) {
        return $(this).off("jqGridInlineBeforeAddRow").on("jqGridInlineBeforeAddRow", function () {
            return callback && callback();
        });
    },
    /**
     * jqGrid 注册 行进入编辑模式时触发事件Event,常用于赋控件初始值，设置控件是否可用等
     * @param {any} callback 参数：(obj, rowid, opt)其中行操作状态可以从opt.extraparam.oper获取
     * @returns
     */
    onInlineEditRowEvent: function (callback) {
        return $(this).off("jqGridInlineEditRow").on("jqGridInlineEditRow", function (obj, rowid, opt) {
            callback && callback(obj, rowid, opt);
        });
    },
    //event 在 jqGrid 编辑模式下保存完行时触发,参数：obj,rowid,res响应结果，tmp行数据，opt选项
    /**
     * jqGrid 注册 行编辑模式下保存完成时事件Event,常用于保存后的一些处理
     * @param {any} callback 参数：(obj,rowid, res, tmp, opt)，res保存后的response,tmp行数据，opt选项
     * @returns
     */
    onInlineAfterSaveRowEvent: function (callback) {
        return $(this).off("jqGridInlineAfterSaveRow").on("jqGridInlineAfterSaveRow", function (obj, rowid, res, tmp, opt) {
            callback && callback(obj, rowid, res, tmp, opt);
        });
    },
    /**
     * jqGrid 注册 行删除后事件
     * @param {any} callback
     * @returns
     */
    onInlineAfterDeleteRowEvent: function (callback) {
        return $(this).off("jqGridAfterDeleteRow ").on("jqGridAfterDeleteRow ", function (obj, rowid) {
            callback && callback(obj, rowid);
        });
    },
    /**
     * jqGrid 注册 行编辑模式下，控件值变化事件Event,常用于编辑行时，值变化后的一些逻辑处理
     * @param {any} callback 参数：(obj, rowid, colname, colvalue)，rowid行id，colname列名，colvalue变化后的值，参照为object{refId:,refName:}。
     * @returns
     */
    onInlineInputChangeEvent: function (callback) {
        return $(this).off("jqGridInlineInputChange").on("jqGridInlineInputChange", function (obj, rowid, colname, colvalue) {
            debugger
            callback && callback(obj, rowid, colname, colvalue);
        });
    }

```

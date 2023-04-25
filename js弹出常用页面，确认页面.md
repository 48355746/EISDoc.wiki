# 弹出确认表单对话框（确认的时候保存单据信息）
* $.confirmFormDialog(title, dataFormModel, initCallback, okCallback) 
## 参数说明
* title窗口标题
* dataformModel显示数据参数
```
{
    "ctrlId": "annex", 
    "fid": "1122222", 
    "tableName": "table1", 
    "colNames": "Id,Fid,Ts,Remark,FileContent", 
    "formStatus": "edit", 
    "readonlyCols": [ ], 
    "editableCols": [ ], 
    "hiddenCols": [ ], 
    "requiredCols": [ ], 
    "showableCols": [ ], 
    "defaultData": { }
}
```
* initCallback初始化函数
* okCallback回调函数

### dataformModel参数说明
* ctrlId jqgrid id
* fid 操作记录id
* tableName 数据表名
* colNames 查询字段
* formStatus form操作状态(edit,view)
* readonlyCols 设置只读字段
* editableCols 设置可编辑字段
* hiddenCols 设置隐藏字段
* requiredCols 必填字段
* showableCols 设置可见字段
* defaultData 


# 确认框，展示页面信息进行确认
* `$.confirmDialog(title, url, data, okCalllback)`
## 参数
* title：标题
* url：页面路径
* data：url 数据
* okCallback:确认按钮回调函数
## 源码
```
$.confirmDialog = function (title, url, data, okCalllback) {
    return $.dialog(title, url, {
        ok: {
            label: "确定",
            className: "btn-primary",
            callback: function () {
                okCalllback && okCalllback();
            }
        },
        cancel: {
            label: $.lang("cancel", "取消"),
            className: "btn-default"
        }
    }, data, true);
};
```
# 弹出表格窗口
```
$.dialogLarge("视频播放统计", "/Basis/Component/GridSection", null, {
    "ctrlId": "watch",
    "table": "FapVideoWatchStat",
    "columns":"*",
    "filters": $.groups().rule('AnnexUid', 'eq', fid).getFilters()
},
function() {
    var $gid = $("#grid-watch");
    $gid.onGridCompleteEvent(function() {
        $gid.eachRow(function(rd, i) {
            $gid.find('#' + i + ' td[aria-describedby="grid-watch_duration"]').text(formatSeconds(rd.duration));
        })
    })
});
```
# 弹出树页面（表必须有层级特性）
```
//@TableName 层级表名
$.dialog('<i class="ace-icon fa fa-arrows"></i> 移动到', "/Basis/Component/TreeSection?tn=@TableName", buttons,
function() {
    //弹出后回调函数
});
```
# 弹出树表页面
```
$.confirmDialog("选择库存商品", "/Basis/Component/TreeGridSection", {
    "treeEntity": "LabStockClassification",
    //树表
    "gridEntity": "LabStock",
    //表格
    "gridJoinColName": "Reclassify",
    //表格中的关联字段
    "gridCols": "*" //表格展示列
    "gridFilters":$.groups().rule('AnnexUid', 'eq', fid).getFilters()
},
function() {
    var data = $("#grid-tg").getSelectedRow();
    if (data === null) {
        return;
    }
},
"large");
```
# 员工选择确认框
```
//isMulti 是否多选
//GetResults();返回多选数据[{"name":"zhangsan","code":"1015186658020036608"}]
//GetResult();返回单个数据{name,code}
var dialog= $.confirmDialog('<i class="ace-icon fa fa-search "></i> 抄送人员选择', '/Basis/Component/EmployeeSelector', { "isMulti": true }, function () {
        var res = GetResults();
        //确认后方法
   }, 'large', function () {
       dialog.find('.modal-body').addClass("no-padding");
       //初始化方法
   });
```
# 普通选择表格确认框
```
//GetResults();返回多选数据[{"name":"zhangsan","code":"1015186658020036608"}]
//GetResult();返回单个数据{name,code}
var dialog= $.confirmDialog('<i class="ace-icon fa fa-search "></i> 抄送人员选择', '/Basis/Component/Selector', {"tn":"table1","cols":"*","filters":{}, "multi": true,"idCol":"Fid","nameCol":"Name" }, function () {
        var res = GetResults();
        //确认后方法
   }, 'large', function () {
       dialog.find('.modal-body').addClass("no-padding");
       //初始化方法
   });
```
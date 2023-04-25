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
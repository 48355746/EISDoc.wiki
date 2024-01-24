# 常规弹出窗口
```
$.dialog(title, url, buttons, data, callback,footer)
```
###  参数说明：
*  title窗口标题
*  url请求地址
* buttons 操作按钮
```
{
                edit: {
                    label: $.lang("edit", "编辑"),
                      className: "btn-primary btn-link",
                      callback: function () {
                          editGuid();
                      }
                 }
 }
```
* data 请求数据
* callback 初始化回调函数
* footer 操作按钮位置，true 底部，false 头部
# 较小
```
$.dialogSmall(title, url, buttons, data, callback,footer)
```
# 较大
```
$.dialogLarge(title, url, buttons, data, callback,footer)
```
# 全屏
```
$.dialogFullscreen(title, url, buttons, data, callback,footer)
```
# 弹出等待框
```
//api,
//参数msg:等待框提示语，可null
 $.loading = function (msg)
//弹出等待框
var dialog= $.loading();
//关闭等待框
$.close(dialog);
```
# 弹出确认表单(Form)对话框（确认的时候保存单据信息）
* $.confirmFormDialog(title, dataFormModel, initCallback, okCallback) 
## 参数说明
* title窗口标题
* dataformModel显示数据参数
```
{
    "ctrlId": "annex", //jqgrid id
    "fid": "1122222", //key value
    "tableName": "table1", //表
    "colNames": "Id,Fid,Ts,Remark,FileContent", //列
    "formStatus": "edit", //form status
    "hasSubTable":true,//包含子表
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



# 确认框，展示页面信息进行确认
* `$.confirmDialog(title, url, data, okCalllback,size,initCallback)`
## 参数
* title：标题
* url：页面路径
* data：url 数据
* okCallback:确认按钮回调函数
* size:大小common,larger,small,fullscreen
* initCallback:弹出框弹出后回调函数

# 弹出表格(Grid)窗口
```
$.showDataGrid = function (title, gridModel, initCallback,size){}
//demo
var gridModel={
    "ctrlId": "watch",
    "table": "FapVideoWatchStat",
    "columns":"*",
    "filters": $.groups().rule('AnnexUid', 'eq', fid).getFilters()
};
$.showDataGrid("视频播放统计",gridModel,
function() {
    var $gid = $("#grid-watch");
    $gid.onGridCompleteEvent(function() {
        $gid.eachRow(function(rd, i) {
            $gid.find('#' + i + ' td[aria-describedby="grid-watch_duration"]').text(formatSeconds(rd.duration));
        })
    })
});
```
# 弹出树(Tree)页面（表必须有层级特性）
```
//@TableName 层级表名
$.dialog('<i class="ace-icon fa fa-arrows"></i> 移动到', "/Basis/Component/TreeSection?tn=@TableName", buttons,
function() {
    //弹出后回调函数
});
```
# 弹出树表(TreeGrid)页面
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
# 员工选择(Employee selector dialog)确认框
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
# 普通选择表格(grid selector dialog)确认框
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
# 日期选择框
```
        var dialog = $.confirmDialog('对话框标题', "/Basis/Component/DatePicker", { "currTime": '2023-01-01',"minTime":'',"maxTime":'' }, function () {
            var date = dialog.find(".date-picker").val();
            if (date === "") {
                $.warningMsg("请选择日期");
                return false;
            }
            //todo your logic
        }, "small")

```
# 日期范围选择框
```
               var dialog = $.confirmDialog('计算区间', "/Basis/Component/RangePicker",
                    {
                        "startTime": '2023-01-01',
                        "endTime": '2023-02-05',
                        "startMinTime": '',
                        "startMaxTime": '',
                        "endMinTime": '',
                        "endMaxTime": ''
                    },
                    function () {
                        var startDate = dialog.find(".start").val();
                        var endDate = dialog.find(".end").val();
                        if (startDate === '') {
                            $.warningMsg("开始日期必须填写");
                            return false;
                        }
                        if (endDate === '') {
                            $.warningMsg("结束日期必须填写");
                            return false;
                        }
                        if (endDate < startDate) {
                            $.warningMsg("开始日期不能大于结束日期");
                            return false;
                        }
                        //todo your logic
                    }, "common")


```
# 弹出数值确认框
```
                        var dialog = $.confirmDialog("均摊", "/Basis/Component/NumberInput", {
                            value: value,
                            min: 0,
                            max: 1,
                            step: 0.000001,
                            decimals: 8,
                            boostat: 0.01,
                            maxboostedstep: 0.02,
                        }, function () {
                            var v = dialog.find(".bootstrap-touchspin input").val();
                        }, "common", null);
```

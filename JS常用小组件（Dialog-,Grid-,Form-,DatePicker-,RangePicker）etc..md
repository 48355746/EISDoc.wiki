# 通用弹出窗口
```
$.bootboxDialog = function (options){},
//参数：
* title:标题
* size:窗口大小small common  large fullscreen
* message:内容
* url:内容url
* buttons 按钮集合{}
* fullscreen 右上角 全屏按钮 true false
* footer 操作按钮位置是否在页脚，默认在页头。true false。
* callback 根据url初始化内容后回调函数。function
* onEscape 关闭窗口事件function
//示例 
var dialog=$.bootboxDialog({title:'标题',size:'common',buttons:{ cancel: {
     label: $.lang("cancel", "取消"),
     className: "btn-default"
 }},footer:true,onEscape:function(){}});
//最大化事件
dialog.off("onFullscreen").on("onFullscreen", function (obj, isfull) {})
```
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
# 弹出表单(Form)对话框（确认的时候保存单据信息）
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

    /**
     * 弹出form表单
     * @param {any} title
     * @param {any} formModel
     * @param {any} buttons
     * @param {any} initCallback
     * @param {any} size
     * @param {any} footer
     * @param {any} closeCallback
     * @returns
     */
    $.showDataForm = function (title, formModel, buttons, initCallback, size, footer, closeCallback) {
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
$.showDataGrid = function (title, gridModel, buttons, initCallback, size,footer,closeCallback){}
//demo
var gridModel={
    "ctrlId": "watch",
    "table": "FapVideoWatchStat",
    "columns":"*",
    "filters": $.groups().rule('AnnexUid', 'eq', fid).getFilters()
};
$.showDataGrid("视频播放统计",gridModel,null,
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
//entity 层级表名
$.showDataTree = function (title, treeModel, buttons, initCallback, size) {}
//demo
$.showDataTree('移动到',{entity:'LevelTable'});
//or
$.showDataTree('移动到',{dataUrl:'/../.',plugins:'CheckBox'});
```
# 弹出树表(TreeGrid)页面
```
$.showTreeGrid = function (title, treegridModel, buttons, initCallback, size) {}
//demo
var treeGridModel={
    "treeEntity": "LabStockClassification",
    //树表
    "gridEntity": "LabStock",
    //表格
    "gridJoinColName": "Reclassify",
    //表格中的关联字段
    "gridCols": "*" //表格展示列
    "gridFilters":$.groups().rule('AnnexUid', 'eq', fid).getFilters()
};
$.showTreeGrid("选择库存商品",treeGridModel)

```
# 员工选择(Employee selector dialog)确认框
```
    /**
    * 显示员工选择框
    * @param {any} title 标题
    * @param {any} isMulti 是否多选 boolean
    * @param {any} okCallback 确认事件，参数为选中的行数据。       
    * @param {any} size 窗口大小
    * @param {any} initCallback 初始化回调
    * @returns
    */
    $.showStaffSelector = function (title, isMulti, okCallback, size, initCallback) {

返回多选数据[{"name":"zhangsan","code":"1015186658020036608"}]
返回单个数据{name,code}
$.showStaffSelector('选择员工',true,function(rds){});
```
# 普通选择表格(grid selector dialog)确认框
```
    /**
     * 通用表格选择
     * @param {any} title
     * @param {any} selModel {"tn":"table1","cols":"*","filters":{}, "multi": true,"idCol":"Fid","nameCol":"Name" }
     * @param {any} okCallback 多选 [{"name":"zhangsan","code":"1015186658020036608"}]，单选 {name,code}
     * @param {any} size 窗口大小
     * @param {any} initCallback 初始化回调
     */
    $.showDataGridSelector = function (title, selModel, okCallback, size, initCallback) {
//demo
$.showDataGridSelector('抄送人员选择',{"tn":"table1","cols":"*","filters":{}, "multi": true,"idCol":"Fid","nameCol":"Name" },function(rd){
//rd为返回的数据
})

```
# 日期选择框
```
    /**
     * 日期选择框
     * @param {any} title 标题
     * @param {any} dateModel { "currTime": '2023-01-01', "minTime": '', "maxTime": '' }
     * @param {any} okCallback 参数为 日期
     */
    $.showDateSelector = function (title, dateModel, okCallback) {}
//demo
 $.showDateSelector('对话框标题',{ "currTime": '2023-01-01',"minTime":'',"maxTime":'' },function(date){});

```
# 日期范围选择框
```
    /**
     * 日期范围选择
     * @param {any} title 标题
     * @param {any} dateRangeModel {
                "startTime": '2023-01-01',
                "endTime": '2023-02-05',
                "startMinTime": '',
                "startMaxTime": '',
                "endMinTime": '',
                "endMaxTime": ''
            }
     * @param {any} okCallback
     */
    $.showDateRangeSelector = function (title, dateRangeModel, okCallback) {}
//demo
 $.showDateRangeSelector('计算区间',{
                        "startTime": '2023-01-01',
                        "endTime": '2023-02-05',
                        "startMinTime": '',
                        "startMaxTime": '',
                        "endMinTime": '',
                        "endMaxTime": ''
                    },function(startDate,endDate){})

```
# 弹出数值确认框
```
    /**
     * 数字确认框
     * @param {any} title 标题
     * @param {any} numberModel {
            value: value,
            min: 0,
            max: 1,
            step: 0.000001,
            decimals: 8,
            boostat: 0.01,
            maxboostedstep: 0.02,
        }
     * @param {any} okCallback 参数为数值
     */
    $.showNumberSelector = function (title, numberModel, okCallback) {}
//demo
$.showNumberSelector("均摊",{
                            value: value,
                            min: 0,
                            max: 1,
                            step: 0.000001,
                            decimals: 8,
                            boostat: 0.01,
                            maxboostedstep: 0.02,
                        },function(numberValue){})
                       
```
# 代码编辑器
```
    /**
     * 代码编辑器,需要引入winbox.js
     * @param {any} title 窗口标题
     * @param {any} language 代码语言 java javascript
     * @param {any} code 代码内容
     * @param {any} closeCallback 关闭回调函数，参数为代码内容
     * @returns
     */
    $.codeEditor = function (title, language, code, closeCallback) {}
    /**
     * 脚本编辑器
     * @param {any} sqlScript
     * @param {any} table1
     * @param {any} table2
     * @param {any} okCallback
     * @param {any} clearCallback
     */
    $.sqlScriptEditor = function (sqlScript, table1, table2, okCallback, clearCallback) {}
    /**
     * 条件编辑器
     * @param {any} condition
     * @param {any} table
     * @param {any} okCallback
     */
    $.conditionEditor = function (condition, table, okCallback) {}
    /**
     * 公式编辑器
     * @param {any} formulaCaseUid 公式套UID
     * @param {any} okCallback
     */
    $.formulaEditor = function (formulaCaseUid,okCallback) {

```
# 加载表格表单
```
    /**
     * load data grid
     * @param {any} gridModel 
     * @param {any} initCallback loaded function
     * @returns
     */
    $.fn.loadDataGrid = function (gridModel, initCallback) {}
    /**
     * load data form
     * @param {any} formModel
     * @param {any} initCallback
     * @returns
     */
    $.fn.loadDataForm = function (formModel, initCallback) {}
```
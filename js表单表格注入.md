# 场景
针对标准表单和表格控件进行js干预时，将使用到js注入。
例如：js控制表单中字段只读，隐藏，计算。表格中列的隐藏，显示等。
# 命名
表名小写.js （新增，编辑注入）。
表名小写-view.js （只读注入）。
```
crmsubproductgift.js
fdbizcontract-view.js
```
# js文件放置路径
表单注入js放置文件夹路径：\wwwroot\Scripts\PluginForm

表格注入js访问文件夹路径: \wwwroot\Scripts\PluginGrid
# 使用
## 表单
全局变量：$frm ,表单jquery对象

```
//根据ID获取表单控件。
var $isApplyGift = $frm.find('#IsApplyGift');
//控件内容change事件
$isApplyGift.on("change", function () {
    //todo
});
//表单提交前校验事件，false不通过，true 通过。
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
//表单加载完事件，设置默认值，设置控件显示隐藏等。
$frm.onFormLoadedEvent(function (obj, fs) {
    
});
```
-view.js 只读表单获取表单数据。
```
var formJsonData = JSON.parse($frm.find("#formJsonData").val());
//表单id
var frmName = $frm[0].id;
```
## 表格
全局变量：$grid，jquery表格对象
```
$grid.onLoadCompleteEvent(function () {
    //数据加载完成，
}).onGridCompleteEvent(function () {
    //表格加载完成
}).onInlineBeforeAddRowEvent(function () {
    //行编辑模式下新增前事件，根据条件是否决定可添加数据，false不可添加，true可添加。
    return true;
}).onInlineEditRowEvent(function (obj, rowid, o) {
    //表格行进入编辑状态事件，设置控件只读隐藏显示等。
    $grid.cellCtrl(rowid, 'totalAmount').disabled();
    $grid.cellCtrl(rowid, 'totalQuantity').disabled();
}).onInlineInputChangeEvent(function (obj, rowid, colname, colvalue) {
    //表格行编辑时控件内容变化事件，参数rowid行id，colname触发事件控件名，colvalue控件值。
    if (colname === 'quantity' || colname === 'price') {
        setProductGiftTotalQuantity(rowid);
        calculateProductGiftAmount(rowid);
    }
    if (colname === 'giftShape') {
        setGiftUnit(rowid);
        setGiftContent(rowid);
        setProductGiftTotalQuantity(rowid);
    }
    if (colname === 'unit') {
        setProductGiftTotalQuantity(rowid);
    }

}).onInlineAfterDeleteRowEvent(function (obj, rowid) {
    //删除行事件
    calculateProductGiftAmount(rowid);
}).onInlineAfterSaveRowEvent(function (obj, rowid, res, tmp, opt) {
    //行编辑模式下行保存完成事件
    var rowDatas = $grid.jqGrid("getRowData", null, true);
    var total = 0;
    $.each(rowDatas, function (i, data) {
        if (isNaN(data.summation) || data.summation === "") {
            data.summation = 0;
        }
        total += parseFloat(data.summation);
    });
    $.msg("总计：" + total);
});
```
# 单据js注入注意事项
-view.js子表状态根据主表值改变时，需要注意表单名称。
```
//frm-grid-bill公共表格，双击查看时表单名称
//frm-bill-view 单据审批中提交人查看审批历史时表单名称。
//frm-bill-approval 审批单据时表单名称
var $frm = $('#frm-grid-bill,#frm-bill-view,#frm-bill-approval');
//下面操作都需要判断$frm是否存在
if ($frm.length > 0) {
   //to do
}
```
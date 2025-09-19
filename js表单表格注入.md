# 场景
针对标准表单和表格控件进行js干预时，将使用到js注入。
例如：js控制表单中字段只读，隐藏，计算。表格中列的隐藏，显示等。
# 开发
系统工具--JavaScript插件。
新增需要注入的表单，4个选项出现。
* form.js --表单编辑状态 注入
* form-view.js --表单查看状态 注入
* grid.js  --表格编辑状态注入
* grid-view.js --表格查看状态注入


# 使用
## 表单
全局变量：$frm ,表单jquery对象

```
//根据ID获取表单控件。
var $isApplyGift = $frm.find('#IsApplyGift');
//控件内容change事件,用于checkbox，select，radio
$isApplyGift.onChange(function (obj,value) {
    let ischecked=$(obj).is(':checked');
});
//控件input和change事件，用于input等输入框
$input.onInputChange(function(obj,value){
   alert(value);
})
    /**设置disabled属性 */
    $.fn.disabled = function () {
        $(this).attr("disabled", true);
    };
    /**取消disabled属性 */
    $.fn.undisabled = function () {
        $(this).attr("disabled", false);
    };
    /**设置readonly属性 */
    $.fn.readonly = function () {
        $(this).attr("readonly", true);
    };
    /**取消readonly属性 */
    $.fn.unreadonly = function () {
        $(this).attr("readonly", false);
    };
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
//流程表单提交之前触发的回调函数
$frm.onFormBeforeSubmitEvent(function (obj, billdata) {
    
});
```
## 验证
```
    /**
     * 拼音校验
     * @returns
     */
    $.fn.addPinYinRule = function () {}
/**
 * 校验两个值相等
 * @param {any} target 目标控件id，带#
 * @param {any} message 提示消息
 * @returns
 */
$.fn.addEqualToRule = function (targetId, message) {})
    /**
     * 大于日期校验
     * @param {any} obj 日期控件或日期值
     * @param {any} message 错误提示消息
     * @returns
     */
    $.fn.addGtDateRule = function (obj, message) {}
    /**
     * 大于等于日期校验
     * @param {any} obj 日期控件或日期值
     * @param {any} message 错误消息
     * @returns
     */
    $.fn.addGeDateRule = function (obj, message) {})
    /**
     * 小于日期校验
     * @param {any} obj 日期控件或日期值
     * @param {any} message 错误提示消息
     * @returns
     */
    $.fn.addLtDateRule = function (obj, message) {})
    /**
     * 小于等于日期校验
     * @param {any} obj 日期控件或日期值
     * @param {any} message 错误消息
     * @returns
     */
    $.fn.addLeDateRule = function (obj, message) {})
    /**
     * 添加必填校验规则
     * @param {any} message
     */
    $.fn.addRequiredRule = function (message) {})
    /**
     * 添加附件非空规则
     * @param {any} uid 附件UID
     * @param {any} message 错误消息
     * @returns
     */
    $.fn.addFileRequiredRule = function (uid, message) {})
    /**
     * 添加大于校验规则
     * @param {any} obj 数值(1)，或控件(#Id)
     * @param {any} message
     * @returns
     */
    $.fn.addGtRule = function (obj, message) {})
    /**
     * 添加大于等于校验规则
     * @param {any} obj 数值(1)，或控件(#Id)
     * @param {any} message
     * @returns
     */
    $.fn.addGeRule = function (obj, message) {})
    /**
     * 添加小于校验规则
     * @param {any} obj 数值(1)，或控件(#Id)
     * @param {any} message
     * @returns
     */
    $.fn.addLtRule = function (obj, message) {})
    /**
     * 添加小于等于校验规则
     * @param {any} obj 数值(1)，或控件(#Id)
     * @param {any} message
     * @returns
     */
    $.fn.addLeRule = function (obj, message) {})
    /**
     * 添加等于校验规则
     * @param {any} targetId obj 数值(1)，或控件(#Id)
     * @param {any} message
     * @returns
     */
    $.fn.addEqRule = function (targetId, message) {})
    /**
     * 移除校验规则
     * @param {any} ruleName 规则名称，可空。
     * @returns
     */
    $.fn.removeValidationRule = function (ruleName) {})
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
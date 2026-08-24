# `common.js` 接口文档

## 1. 说明

本文基于以下源码整理：

- `samples/Eis.WebHost/wwwroot/Scripts/Basic/common.js`

补充说明：

1. 本文以当前 `samples` 目录下这份 `common.js` 为准。
2. 如果 `sass` 目录中的同步版本与这里有差异，请优先以当前运行站点实际引用的这份文件为准。

整理范围包括：

1. `$.xxx` 全局工具方法
2. `$.fn.xxx` jQuery 扩展方法
3. `HtmlUtil`
4. `FileUtil`

不包含：

1. 第三方库原生 API
2. 其他脚本文件里的扩展方法

## 2. 接口总览

`common.js` 里的公开接口主要分成这些模块：

1. 弹窗与对话框
2. jQuery 控件扩展
3. 通用业务数据操作
4. Ajax 与 HTTP 请求
5. 多语与消息提示
6. 文件、图片与下载
7. 日期、金额、字符串工具
8. jqGrid 过滤器构造
9. 全局工具对象

## 3. 弹窗与对话框

### 3.1 `$.bootboxDialog(options)`

统一封装 `bootbox.dialog`。

```js
var dialog = $.bootboxDialog({
    size: "large",
    title: "标题",
    url: "/demo/page",
    buttons: {},
    data: {},
    footer: false,
    callback: function () {}
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `size` | `string` | `common`、`small`、`large`、`fullscreen` |
| `title` | `string` | 弹窗标题 |
| `url` | `string` | 加载内容地址 |
| `buttons` | `object` | bootbox 按钮配置 |
| `data` | `object` | `.load()` 时提交的数据 |
| `footer` | `boolean` | 是否显示 footer |
| `callback` | `function` | 内容加载后回调 |

返回值：

- `bootbox` dialog 对象

示例：

```js
$.bootboxDialog({
    size: "large",
    title: "编辑",
    url: "/Basis/Component/DataForm",
    data: { fid: "123" },
    buttons: {
        cancel: { label: $.lang("cancel", "取消"), className: "btn-default" },
        ok: {
            label: $.lang("ok", "确定"), className: "btn-primary",
            callback: () => {
                const result = okCalllback?.();
                if (typeof result === 'boolean') return result;
            }
        }
    },
    callback: function () {
        console.log("加载完成");
    }
});
```

### 3.2 `$.dialog(title, url, buttons, data, callback, footer)`

普通尺寸弹窗。

```js
$.dialog("标题", "/demo/page", buttons, data, callback, footer);
```

### 3.3 `$.dialogSmall(title, url, buttons, data, callback, footer)`

小尺寸弹窗。

```js
$.dialogSmall("标题", "/demo/page", buttons, data, callback, footer);
```

### 3.4 `$.dialogLarge(title, url, buttons, data, callback, footer)`

大尺寸弹窗。

```js
$.dialogLarge("标题", "/demo/page", buttons, data, callback, footer);
```

### 3.5 `$.dialogFullscreen(title, url, buttons, data, callback, footer)`

全屏弹窗。

```js
$.dialogFullscreen("标题", "/demo/page", buttons, data, callback, footer);
```

### 3.6 `$.confirmDialog(title, url, data, okCallback, size, showCallback)`

带“确定 / 取消”的确认弹窗。

```js
$.confirmDialog("确认提交", "/demo/page", data, function () {
    console.log("点击确定");
}, "common", function () {
    console.log("弹窗展示后");
});
```

### 3.7 `$.confirmFormDialog(title, dataFormModel, initCallback, okCallback, showCallback)`

弹出 DataForm 确认表单窗口。

```js
$.confirmFormDialog(title, dataFormModel, initCallback, okCallback, showCallback);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 弹窗标题 |
| `dataFormModel` | `object` | DataForm 模型 |
| `initCallback` | `function` | 表单初始化回调 |
| `okCallback` | `function` | 点击“确定”并保存成功后的回调 |
| `showCallback` | `function` | 弹窗显示完成后的回调 |

行为说明：

1. 内部会把 `dataFormModel.showGroups` 设为 `false`。
2. 弹窗内容来自 `/basis/component/dataform`。
3. 点击“确定”时会调用 `$('#frm-' + dataFormModel.ctrlId).formSave()`。
4. 只有保存成功时，才会执行 `okCallback(res.data)`。
5. 弹窗显示后会尝试重新初始化富文本，并触发 `showCallback`。

示例：

```js
var dataFormModel = {
    ctrlId: "cancelcontract",
    fid: rd.fid,
    tableName: "EmpContract",
    colNames: "*",
    formStatus: "edit"
};

$.confirmFormDialog("终止合同", dataFormModel, function () {
    var $frm = $("#frm-cancelcontract");
    $frm.find("#ContEndDate").addRequiredRule("实际合同结束日期需要填写");
}, function (data) {
    console.log(data);
});
```

### 3.8 `$.confirmDataGrid(title, gridModel, okCallback, size, initCallback, showCallback)`

弹出带“确定 / 取消”按钮的 Grid 选择窗口。

```js
$.confirmDataGrid(
    title,
    gridModel,
    okCallback,
    size,
    initCallback,
    showCallback
);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 标题 |
| `gridModel` | `object` | Grid 配置模型 |
| `okCallback` | `function` | 点击确定后的回调 |
| `size` | `string` | 弹窗尺寸 |
| `initCallback` | `function` | 初始化回调 |
| `showCallback` | `function` | 弹窗显示后回调 |

行为说明：

1. 内部加载 `/Basis/Component/GridSection`
2. 会自动把 `gridModel` 包成 `{ Grids: [gridModel] }`
3. 本质上是 `$.confirmDialog(...)` 的 Grid 场景封装

示例：

```js
$.confirmDataGrid("选择数据", gridModel, function () {
    console.log("点击确定");
}, "large");
```

## 4. jQuery 控件扩展

### 4.1 `$.fn.tclick(onclick)`

兼容 `touchstart` 和 `click` 的统一点击绑定。

```js
$button.tclick(function (e) {
    console.log("clicked");
});
```

返回值：

- 当前 jQuery 对象，可链式调用

### 4.2 `$.fn.disabled()`

设置 `disabled=true`。

```js
$input.disabled();
```

### 4.3 `$.fn.undisabled()`

取消 `disabled`。

```js
$input.undisabled();
```

### 4.4 `$.fn.readonly()`

设置 `readonly=true`。

```js
$input.readonly();
```

### 4.5 `$.fn.unreadonly()`

取消 `readonly`。

```js
$input.unreadonly();
```

### 4.6 `$.fn.autoWindowHeight(adjustment)`

根据窗口高度自动计算当前元素高度。

```js
$panel.autoWindowHeight(20);
```

参数：

- `adjustment`：额外减去的高度

### 4.7 `$.fn.fap_scroll(height)`

给当前元素初始化 `ace_scroll` 滚动条。

```js
$tree.fap_scroll();
$tree.fap_scroll(400);
```

说明：

1. 传数字时直接使用指定高度
2. 不传时按窗口剩余高度自动计算

### 4.8 `$.fn.doScroll(size)`

旧版滚动条方法，源码标记为“弃用”。

```js
$panel.doScroll();
$panel.doScroll(300);
```

## 5. 通用业务数据操作

### 5.1 `$.showAuditLogs(tn, fid)`

弹出指定数据的审计日志窗口。

```js
$.showAuditLogs("FdSupplier", fid);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名或实体名 |
| `fid` | `string` | 数据主键 |

行为说明：

1. 内部打开 `/basis/component/auditlogs`
2. 实际走的是 `$.dialogLarge(...)`

### 5.2 `$.deleteData(keyName, keyValues, tn, callback)`

调用通用删除接口删除数据。

```js
$.deleteData(keyName, keyValues, tableName, callback);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `keyName` | `string` | 主键字段名 |
| `keyValues` | `array` | 主键值数组 |
| `tn` | `string` | 表名 |
| `callback` | `function` | 删除成功回调 |

行为说明：

1. 内部提交到 `/basis/api/core/delete`。
2. 请求体包含 `tableName`、`key`、`keyValues`、`oper: "del"`。
3. 删除成功后会先执行 `callback()`，再显示 `rv.msg`。

示例：

```js
$.deleteData("Fid", ["1001", "1002"], "FdSupplier", function () {
    $("#grid-supplier").refresh();
});
```

### 5.3 `$.queryData(opts, cb, async, other)`

调用通用列表接口查询数据。

```js
$.queryData({
    table: "FdSupplier",
    columns: "Fid,Name",
    filters: {
        groupOp: "AND",
        rules: [{ field: "Name", op: "cn", data: "测试" }]
    }
}, function (list) {
    console.log(list);
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `opts` | `object` | 查询 payload |
| `cb` | `function` | 查询成功回调 |
| `async` | `boolean` | 是否异步，默认 `true` |
| `other` | `object` | 额外 Ajax 配置 |

行为说明：

1. 内部提交到 `/basis/api/core/data/list`
2. 本质上是对 `$.ajaxPost(...)` 的业务封装

### 5.4 `$.getData(opts)`

同步获取一条数据。

```js
var row = $.getData({
    table: "FdSupplier",
    columns: "Fid,Name",
    filters: {
        groupOp: "AND",
        rules: [{ field: "Fid", op: "eq", data: fid }]
    }
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `opts` | `object` | 查询 payload |

返回值：

- 查询到时返回第一条对象
- 未命中时返回 `undefined`

行为说明：

1. 内部会强制加 `opts.top = 1`
2. 使用同步请求，调用期间会阻塞 UI
3. 适合“必须先拿到数据再继续渲染”的场景

### 5.5 `$.saveData(tn, oper, mainData, afterSaveCallback)`

调用通用保存接口保存数据。

```js
$.saveData(tableName, oper, mainData, afterSaveCallback);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名或元数据实体名 |
| `oper` | `string` | 操作类型：`add` / `edit` / `del` |
| `mainData` | `object` | 提交的数据对象 |
| `afterSaveCallback` | `function` | 保存成功回调 |

行为说明：

1. 内部会把 `mainData.oper = oper`。
2. 提交地址是 `/Basis/Api/Core/savedata?EntityName=` + `tn`。
3. 保存成功后会先执行 `afterSaveCallback(rv.data)`。
4. 如果回调不存在，或回调返回值不是 `true`，会继续弹出默认成功消息 `rv.msg`。
5. 如果回调显式返回 `true`，则抑制默认成功提示。

示例：

```js
$.saveData("FdSupplier", "add", {
    Name: "测试供应商",
    SupplierType: "A"
}, function (data) {
    console.log(data);
    return true;
});
```

### 5.6 `$.batchSaveData(tn, oper, rows, cb)`

批量保存多行数据。

```js
$.batchSaveData("FdSupplierContact", "edit", rows, function (rv) {
    console.log(rv);
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名 |
| `oper` | `string` | 操作类型 |
| `rows` | `array` | 多行数据数组 |
| `cb` | `function` | 保存成功回调 |

行为说明：

1. 内部提交到 `/Basis/Api/Core/batch/savedata`
2. 请求体结构为 `{ TableName, oper, rows }`

### 5.7 `$.existData(tn, filters)`

调用通用存在性检查接口。

```js
var exists = $.existData(tableName, filters);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名 |
| `filters` | `object` | jqGrid 风格过滤条件 |

返回值：

- `true`：存在
- `false`：不存在

行为说明：

1. 内部调用 `/basis/api/core/data/exist`。
2. 使用同步请求。

示例：

```js
var filters = {
    groupOp: "AND",
    rules: [
        { field: "Name", op: "eq", data: "测试供应商" }
    ]
};

var exists = $.existData("FdSupplier", filters);
if (exists) {
    $.warningMsg("供应商已存在");
}
```

### 5.8 `$.dataCount(tn, col, filters)`

统计满足条件的记录数。

```js
var count = $.dataCount("FdSupplier", "Fid", {
    groupOp: "AND",
    rules: [{ field: "IsEnable", op: "eq", data: true }]
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名 |
| `col` | `string` | 统计列名，通常传主键列或 `*` |
| `filters` | `object` | jqGrid 风格过滤条件 |

返回值：

- `number` 记录数

行为说明：

1. 内部调用 `/basis/api/core/data/count`
2. 使用同步请求

### 5.9 `$.dataSum(tn, col, filters)`

统计指定列的汇总值。

```js
var totalAmount = $.dataSum("FdOrder", "Amount", {
    groupOp: "AND",
    rules: [{ field: "BillStatus", op: "eq", data: "Passed" }]
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `tn` | `string` | 表名 |
| `col` | `string` | 需要汇总的数字列 |
| `filters` | `object` | jqGrid 风格过滤条件 |

返回值：

- `number` 汇总值

行为说明：

1. 内部调用 `/basis/api/core/data/sum`
2. 使用同步请求

### 5.10 `$.checkFormDataChange(formData)`

检测表单数据是否有变化。

```js
var changed = $.checkFormDataChange(formData);
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `formData` | `object` | 一般传 `$("#form").collectionFromData()` 的返回值 |

返回值：

- `true`：有变化或可提交
- `false`：没有变化

行为说明：

1. 当前实现不是逐字段比较旧值和新值。
2. 它是通过比对 `formData` 与 `formData.mainData` 的键集合，判断当前 payload 是否只有系统基础字段。
3. 如果只有容器字段和主键、时间戳等基础字段，会返回 `false`。
4. 用途更接近“是否提交了实质业务数据”，而不是“编辑前后是否发生字段修改”。

示例：

```js
var formData = $("#frm-edit").collectionFromData();
if (!$.checkFormDataChange(formData)) {
    $.warningMsg("没有可提交的业务数据");
    return;
}
```

## 6. Ajax 与 HTTP 请求

### 6.1 `$.randomUrl(url)`

给 URL 附加时间戳参数，用于防缓存。

```js
var url = $.randomUrl("/api/demo");
```

返回值：

- 新的 URL 字符串

### 6.2 `$.delete(url, data, callback)`

发送 `DELETE` 请求。

```js
$.delete("/api/demo/1", function (rv) {
    console.log(rv);
});
```

也支持：

```js
$.delete("/api/demo/1", { id: 1 }, function (rv) {
    console.log(rv);
});
```

### 6.3 `$.getSync(url, data, callback, type)`

同步 `GET` 请求。

```js
$.getSync("/api/demo", { id: 1 }, function (rv) {
    console.log(rv);
}, "json");
```

### 6.4 `$.postSync(url, data, callback, type)`

同步 `POST` 请求。

```js
$.postSync("/api/demo", { id: 1 }, function (rv) {
    console.log(rv);
}, "json");
```

### 6.5 `$.ajaxSync(method, url, data, callback, type)`

通用同步 Ajax。

```js
$.ajaxSync("post", "/api/demo", { id: 1 }, function (rv) {
    console.log(rv);
}, "json");
```

### 6.6 `$.ajaxPost(url, data, callback, async)`

按 JSON 方式提交 `POST` 请求。

```js
$.ajaxPost("/basis/api/core/typeahead", {
    entity: "User",
    query: "adm"
}, function (rv) {
    console.log(rv);
});
```

参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `url` | `string` | 请求地址 |
| `data` | `object` | 会被 `JSON.stringify` |
| `callback` | `function` | 成功回调 |
| `async` | `boolean` | 是否异步，默认 `true` |

## 7. 多语与消息提示

### 7.1 `$.lang(langkey, langValue)`

取多语文本。

```js
var text = $.lang("cancel", "取消");
```

返回值：

- 多语转换后的字符串

### 7.2 `$.msg(message, position)`

普通提示消息。

```js
$.msg("保存成功");
```

### 7.3 `$.errorMsg(message, position)`

错误提示消息。

```js
$.errorMsg("保存失败");
```

### 7.4 `$.warningMsg(message, position)`

警告提示消息。

```js
$.warningMsg("请先选择数据");
```

说明：

1. 这三个方法内部都基于 `gritter`
2. 默认显示位置是 `gritter-center`

## 8. 文件、图片与下载

### 8.1 `$.compressImage(file, uploadCallback)`

压缩图片后回调。

```js
$.compressImage(file, function (result) {
    console.log(result);
});
```

说明：

1. 内部基于 `ImageCompressor`
2. 默认压缩质量 `0.9`
3. 成功后把压缩结果传给回调

### 8.2 `$.downloadFile(params, url)`

通过 `POST` 请求下载文件。

```js
$.downloadFile({ id: 1 }, "/api/export");
```

说明：

1. 内部使用 `XMLHttpRequest`
2. 响应类型为 `blob`
3. 会自动读取响应头里的文件名并触发浏览器下载

## 9. 日期、金额、字符串工具

### 9.1 `$.toThousands(num)`

数字千分位格式化。

```js
$.toThousands(1234567);
// 1,234,567
```

### 9.2 `$.timestampToDate(ts)`

秒级时间戳转 `Date`。

```js
var date = $.timestampToDate(1710000000);
```

### 9.3 `$.dateToTimestamp(date)`

日期转秒级时间戳。

```js
var ts = $.dateToTimestamp("2026-05-27");
```

### 9.4 `$.formatDateStr(fmt, date)`

格式化日期。

```js
var s = $.formatDateStr("Y-m-d H:i:s", new Date());
```

支持占位符：

- `Y` 年
- `m` 月
- `d` 日
- `H` 时
- `i` 分
- `s` 秒

### 9.5 `$.chineseDigit(n)`

金额转中文大写。

```js
var cn = $.chineseDigit(1234.56);
```

### 9.6 `$.getQueryStringArg(key)`

按名称获取 URL 参数。

```js
var fid = $.getQueryStringArg("fid");
```

行为说明：

1. 内部从 `$.getQueryStringArgs()` 返回对象中按键取值
2. 没有命中时返回 `undefined`

### 9.7 `$.getQueryStringArgs()`

获取 URL 参数对象。

```js
var params = $.getQueryStringArgs();
```

返回值示例：

```js
{
    fid: "123",
    type: "edit"
}
```

### 9.8 `$.randomString(len)`

生成随机字符串。

```js
var s = $.randomString(16);
```

## 10. jqGrid 过滤器构造

### 10.1 `$.groups(gop)`

构造 jqGrid `filters` 对象。

```js
var cgroup = $.groups("OR")
    .rule("field1", "eq", 4)
    .rule("field2", "cn", 5)
    .getFilters();

var filters = $.groups("AND")
    .rule("field3", "eq", "2")
    .rule("field4", "lt", 2)
    .groups(cgroup)
    .getFilters();
```

返回对象包含这几个方法：

| 方法 | 说明 |
| --- | --- |
| `rule(field, op, data)` | 添加规则 |
| `groups(groupFilters)` | 添加嵌套分组 |
| `getFilters()` | 取最终 filters 对象 |

## 11. 全局工具对象

### 11.1 `HtmlUtil`

HTML 处理工具。

#### `HtmlUtil.htmlDecode(value)`

HTML 解码。

```js
HtmlUtil.htmlDecode("&lt;b&gt;abc&lt;/b&gt;");
```

#### `HtmlUtil.htmlEncode(value)`

HTML 编码。

```js
HtmlUtil.htmlEncode("<b>abc</b>");
```

#### `HtmlUtil.htmlTagRemove(str)`

去掉 HTML 标签、空格和 `&nbsp;`。

```js
HtmlUtil.htmlTagRemove("<div> abc </div>");
```

### 11.2 `FileUtil`

文件相关工具。

#### `FileUtil.toUserFriendlyString(fileSize)`

文件大小转友好格式。

```js
FileUtil.toUserFriendlyString(15360);
// 15 KB
```

#### `FileUtil.fileIconSettings`

文件扩展名对应的图标映射表。

常见键：

- `doc`
- `xls`
- `ppt`
- `pdf`
- `zip`
- `txt`
- `jpg`
- `png`
- `file`

#### `FileUtil.fileExtSettings`

文件扩展名识别规则。

每个键对应一个函数，例如：

```js
FileUtil.fileExtSettings.pdf("report.pdf");
```

#### `FileUtil.getFileIcon(extension)`

根据扩展名返回图标 HTML。

```js
var icon = FileUtil.getFileIcon("report.pdf");
```

## 12. 使用建议

最常用的几组接口通常是：

1. 弹窗：`$.dialog`、`$.dialogLarge`、`$.confirmDialog`
2. 数据操作：`$.saveData`、`$.deleteData`、`$.existData`、`$.dataCount`、`$.dataSum`
3. 请求：`$.ajaxPost`、`$.getSync`、`$.postSync`
4. 消息：`$.msg`、`$.warningMsg`、`$.errorMsg`
5. 控件：`disabled`、`undisabled`、`readonly`、`unreadonly`
6. 工具：`$.randomUrl`、`$.formatDateStr`、`$.chineseDigit`

## 13. 组合示例

```js
$(function () {
    var $input = $("#UserName");

    $input.readonly();

    $("#btn-open").on("click", function () {
        $.dialogLarge("选择用户", "/Basis/Component/UserSelector", null, null, function () {
            $.msg("弹窗加载完成");
        });
    });

    $("#btn-load").on("click", function () {
        $.ajaxPost("/basis/api/core/typeahead", {
            entity: "User",
            colName: "Name",
            query: "adm"
        }, function (rv) {
            console.log(rv);
        });
    });

    $("#btn-download").on("click", function () {
        $.downloadFile({ fid: "123" }, "/api/export");
    });
});
```

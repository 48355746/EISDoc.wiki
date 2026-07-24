# `dataGrid.js` 接口文档

## 1. 说明

本文根据以下源码整理：

- `samples/Eis.WebHost/wwwroot/Scripts/Controls/dataGrid.js`

整理范围包含：

1. `$.jgrid.defaults` 上追加的默认行为
2. `$.fn.extend(...)` 定义的 jqGrid 实例方法
3. `$.jqgrid_custom` 自定义格式化器、编辑器、控件初始化器
4. `$.jqgrid_custom_validate` 自定义校验器
5. `$.jqgrid_search` 高级查询面板控件初始化器

本文不展开底部那类仅用于全局事件代理的内部监听代码，例如文档级附件点击、参照点击之类的委托绑定。

## 2. 分类总览

按用途看，`dataGrid.js` 的对外接口大致分成 7 组：

1. Grid 生命周期与布局适配
2. 行内编辑与批量保存
3. 行、列、单元格与客户端数据操作
4. 查询、刷新与选中行读取
5. 工具栏、分页栏与业务按钮初始化
6. 表单弹窗与 Grid 事件绑定
7. 自定义单元格组件、校验器与查询控件初始化器

## 3. `$.jgrid.defaults` 默认扩展

### 3.1 `serializeGridData(postData)`

作用：

- 统一把 jqGrid 请求参数序列化成 JSON 字符串
- 如果 `postData.filters` 是字符串，会先转回对象再整体提交

当前还顺手设置了：

- `mtype = "post"`
- `ajaxGridOptions.contentType = "application/json; charset=utf-8"`

示例：

```js
$("#grid-user").jqGrid({
    url: "/basis/api/core/query",
    datatype: "json",
    postData: {
        query: { table: "SysUser", columns: "Id,Fid,Name" },
        filters: JSON.stringify($.rules("Name", "cn", "张三"))
    }
});
```

## 4. Grid 实例方法 `$.fn.xxx`

下面的 `$grid` 统一表示 jqGrid 的 jQuery 对象，例如：

```js
var $grid = $("#grid-user");
```

### 4.1 生命周期与布局适配

| 方法 | 说明 |
| --- | --- |
| `gridDestroy()` | 销毁当前 jqGrid 实例 |
| `registerDestroy()` | 在 `ajaxloadstart.page` 时自动 `gridUnload` 并清理对话框 |
| `autoWidth()` | 按父容器宽度重新设置 Grid 宽度 |
| `customColumnSet()` | 监听拖拽换列、调整列宽，并把列宽配置回写服务端 |
| `registerAutoWidth(tabControl, tabItem)` | 监听窗口缩放、侧栏折叠、Tab 切换、Widget 全屏并自动执行 `autoWidth()` |

示例：

```js
var $grid = $("#grid-user");

$grid.registerDestroy();
$grid.registerAutoWidth("myTab", "tab-user");
$grid.customColumnSet();
```

### 4.2 行内编辑与批量保存

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `saveGridData()` | `boolean` | 保存当前所有处于编辑态的行 |
| `saveSubgridRow(rowid)` | `[success, data, rowid]` | 保存指定行，并返回保存结果、响应数据、内部行 id |
| `getRowNum(rowid)` | `number` | 获取行序号索引 |
| `hasEditableRow()` | `boolean` | 判断表格里是否有正在编辑的行 |
| `getRowidByValue(columnName, targetValue, isRef=false)` | `string \| null` | 按列值反查 `rowid` |
| `batchEdit(callback)` | 无 | 让所有行进入编辑态，可对每行执行回调 |
| `batchSave()` | 无 | 批量保存全部行 |
| `batchCancel()` | 无 | 批量取消编辑，恢复原值 |

示例：

```js
$grid.batchEdit(function (rowid) {
    $grid.setEditRule("Quantity", {
        required: true,
        custom: true,
        custom_func: $.jqgrid_custom_validate.gtZero
    });
});

var ok = $grid.saveGridData();
if (!ok) {
    $.warningMsg("请先处理子表校验错误");
}
```

### 4.3 行、列、单元格与客户端数据操作

#### 4.3.1 列显示与记录删除

| 方法 | 说明 |
| --- | --- |
| `hideGridCol(...cols)` | 隐藏一列或多列 |
| `showGridCol(...cols)` | 显示一列或多列 |
| `records()` | 获取总记录数 |
| `removeAllRows()` | 只在客户端移除全部行 |
| `deleteAllRows()` | 删除全部行，必要时调用服务端删除接口 |
| `deleteSelectedRows()` | 删除当前选中行 |
| `setRowStyle(rowid, className)` | 给指定行附加 CSS 类 |

示例：

```js
$grid.hideGridCol("CreateBy", "CreateDate");
$grid.setRowStyle(rowid, "warning");
$grid.deleteSelectedRows();
```

#### 4.3.2 数值、行集合与遍历

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `sum(...cols)` | `object` | 计算一个或多个列的合计值 |
| `getAllRowids()` | `string[]` | 获取所有行 ID |
| `getAllRows()` | `object[]` | 获取所有客户端行数据 |
| `eachRow(callback)` | 无 | 遍历所有行 |
| `formatRowData(callback)` | 无 | 批量格式化行数据并回写 |
| `initOperColumnMenu(operColFormatCallback, otherColFormatCallback)` | 无 | 统一重绘操作列和其它列显示值 |

示例：

```js
var total = $grid.sum("Amount", "Tax");

$grid.eachRow(function (rowData, rowid) {
    if (rowData.Status === "Disable") {
        $grid.setRowStyle(rowid, "text-muted");
    }
});
```

#### 4.3.3 单元格读写与规则调整

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `cellCtrl(rowid, colName, isref)` | `jQuery` | 取编辑态单元格控件 |
| `getCellValue(rowid, colName, isRef)` | 任意 | 同时兼容只读态和编辑态取值 |
| `setCellValue(rowid, colName, colValue)` | 无 | 设置单元格值并触发 `change` |
| `setRowCellValue(rowid, rowData)` | 无 | 一次设置一行多个单元格值 |
| `setEditRule(columnName, editRule)` | 无 | 合并指定列的 `editrules` |
| `setSearchRule(columnName, searchoptions)` | 无 | 合并指定列的 `searchoptions` |
| `setInitData(initData)` | 无 | 设置新增时的默认值，参数object |
| `setSummaryData(summaryData)` | 无 | 设置汇总行数据，参数object |

说明：

1. 当前版本的 `setEditRule` 是合并，不是整对象覆盖。
2. `getCellValue` 遇到参照列时，可能返回 `{ refId, refName }`。

示例：

```js
var rowid = $grid.getRowidByValue("Code", "A001");

$grid.setCellValue(rowid, "Quantity", 10);
$grid.setRowCellValue(rowid, {
    Price: 100,
    Amount: 1000
});

$grid.setEditRule("Quantity", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});

$grid.setSearchRule("Status", {
    sopt: ["eq", "ne"],
    clearSearch: false
});
```

### 4.4 查询、刷新与选中行读取

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `getSelectedRows()` | `object[] \| null` | 获取当前选中行集合，兼容单选与多选 |
| `getSelectedRow()` | `object \| null` | 获取当前选中的单行数据 |
| `refresh()` | 无 | 重新加载 Grid，保留当前参数 |
| `search(filters)` | 无 | 通过 `postData.filters` 追加搜索条件 |
| `reload(filters)` | 无 | 通过 `postData.query.filters` 覆盖底层查询条件 |
| `showQuickSearchbar()` | 无 | 打开顶部快速过滤栏 |
| `globalLoadComplete()` | 无 | 内部统一初始化 tooltip |
| `globalGridComplete()` | 无 | 内部统一处理移动端分页栏位置和 resize |

示例：

```js
var filters = $.groups("AND")
    .rule("Status", "eq", "Enable")
    .rule("Name", "cn", "张")
    .getFilters();

$grid.search(filters);

var selected = $grid.getSelectedRows();
if (selected) {
    console.log(selected);
}
```

### 4.5 工具栏、分页栏与业务按钮初始化

#### 4.5.1 通用分页按钮

| 方法 | 说明 |
| --- | --- |
| `addPagerButton(position, caption, title, id, icons, callback)` | 向分页栏追加自定义按钮，返回按钮 jQuery 对象 |
| `initDefaultToolbar(search, searchTitle, refresh, refreshTitle, queryProgram)` | 初始化标准搜索/刷新工具栏，并支持常用查询 |
| `initInlineNavToolbar(hasadd, hasedit, hasdelete, hasbatchedit, hassave, hascopy, hasimport)` | 初始化行内编辑按钮组 |
| `initSimpleSearchButton(title)` | 初始化顶部快速搜索开关 |

示例：

```js
$grid.initDefaultToolbar(true, "高级查询", true, "刷新", true);
$grid.initSimpleSearchButton("快速筛选");
```

#### 4.5.2 常用业务按钮

| 方法 | 说明 |
| --- | --- |
| `initViewButton(title, callback, allowViewEdit)` | 查看详情按钮 |
| `initAddButton(title, callback)` | 新增按钮 |
| `initEditButton(title, callback)` | 编辑按钮 |
| `initDeleteButton(title)` | 删除按钮 |
| `initCopyButton(title)` | 复制按钮 |
| `initBatchEditButton(title)` | 批量编辑表单按钮 |
| `initTrackHistoryButton(title)` | 追溯历史按钮 |

示例：

```js
$grid.initAddButton("新增");
$grid.initEditButton("编辑");
$grid.initDeleteButton("删除");
$grid.initViewButton("查看");
$grid.initCopyButton("复制");
```

#### 4.5.3 导入导出与分析按钮

| 方法 | 说明 |
| --- | --- |
| `initImportButton(title)` | Excel 导入向导 |
| `initExportExcelButton(title)` | Excel 导出向导 |
| `initExportWordButton(title, bid)` | Word 模板导出向导 |
| `initPrintButton(title)` | 打印按钮 |
| `initExportFileButton(title="导出附件")` | 批量导出附件压缩包 |
| `initDownloadButton(title="下载附件")` | 打开文件仓库下载面板 |
| `initChartButton(title)` | 打开图表分析面板 |

示例：

```js
$grid.initImportButton("导入");
$grid.initExportExcelButton("导出 Excel");
$grid.initExportWordButton("导出 Word", "BIZ_DOCX_TEMPLATE");
$grid.initChartButton("图表分析");
```

### 4.6 表单弹窗

#### 4.6.1 `showFormDialog(title, icon, fid, fs, initData, initFormDataCallback, allowViewEdit)`

作用：

- 统一打开数据表单弹窗
- 支持 `add / edit / view`
- 支持主表、子表、上一条/下一条、保存并继续新增、刷新当前表单

参数说明：

| 参数 | 说明 |
| --- | --- |
| `title` | 弹窗标题 |
| `icon` | 标题图标 class |
| `fid` | 主数据 `Fid`，新增时通常传 `0` |
| `fs` | 表单状态，常见值：`add`、`edit`、`view` |
| `initData` | 默认数据 |
| `initFormDataCallback` | 表单加载后的初始化回调 |
| `allowViewEdit` | 查看态是否允许切换编辑 |

示例：

```js
$grid.showFormDialog(
    "编辑",
    "fa fa-pencil",
    rowData.fid,
    "edit",
    {},
    function () {
        $("#frm-grid-user #UserName").focus();
    }
);
```

### 4.7 Grid 事件快捷绑定器

| 方法 | 触发时机 |
| --- | --- |
| `onBeforeRequest(callback)` | Grid 发起请求前 |
| `onLoadCompleteEvent(callback)` | 数据加载完成 |
| `onSelectRow(callback)` | 选中行变化 |
| `onBeforeCopy(callback)` | 复制行前 |
| `onGridCompleteEvent(callback)` | Grid DOM 绘制完成 |
| `onInlineBeforeAddRowEvent(callback)` | 行内新增前 |
| `onInlineEditRowEvent(callback)` | 行进入编辑态 |
| `onInlineAfterSaveRowEvent(callback)` | 行内保存后 |
| `onInlineAfterDeleteRowEvent(callback)` | 行删除后 |
| `onInlineInputChangeEvent(callback)` | 行内输入框值变化 |

示例：

```js
$grid.onLoadCompleteEvent(function (obj, data) {
    console.log("load complete", data);
});

$grid.onInlineEditRowEvent(function (obj, rowid) {
    $grid.setEditRule("Quantity", {
        required: true,
        custom: true,
        custom_func: $.jqgrid_custom_validate.gtZero
    });
});
```

## 5. `$.jqgrid_custom` 自定义组件与格式化器

## 5.1 命名规律

`$.jqgrid_custom` 里的接口基本遵循下面这套约定：

| 后缀 | 用途 |
| --- | --- |
| `Format` | 单元格显示格式化 |
| `Unformat` | 从显示值还原底层值 |
| `Init` | 编辑控件初始化 |
| `Element` | 自定义编辑器 HTML / jQuery 元素 |
| `Value` | 自定义编辑器取值/设值 |

此外还有两个通用辅助方法：

| 方法 | 说明 |
| --- | --- |
| `validationCell(elem, errmsg, irow, icol)` | 给单元格挂校验错误样式和提示 |
| `clearQuickSearchbar(stype, elem, value)` | 清空快速查询控件，兼容多选下拉 |

## 5.2 组件族清单

| 组件族 | 相关方法 | 作用 |
| --- | --- | --- |
| 图标 | `iconFormat / iconUnformat / iconInit / iconElement / iconValue` | 图标选择与显示 |
| 颜色 | `colorFormat / colorUnformat / colorInit / colorElement / colorValue` | 颜色选择器 |
| 评分 | `ratingFormat / ratingUnformat / ratingInit / ratingElement / ratingValue` | 星级评分 |
| 密码 | `passwordFormat / passwordUnformat` | 密码脱敏显示 |
| 多选下拉 | `multiComboboxFormat / multiComboboxUnformat / multiComboboxInit / multiComboboxElement / multiComboboxValue` | 多选枚举 |
| 附件 | `fileFormat / fileUnformat / fileInit / fileElement / fileValue` | 附件上传与查看 |
| 数值滑条 | `sliderInit` | 滑动范围控件 |
| 数字微调 | `numberInit` | TouchSpin 数字输入 |
| 图片 | `imageFormat / imageUnformat / imageInit / imageElement / imageValue` | 图片预览/编辑 |
| 城市联动 | `cityInit` | 省市区选择 |
| 多语言 | `multilangFormat / multilangUnformat / multilangInit / multilangElement / multilangValue` | 多语字段 |
| 单选参照 | `referenceFormat / referenceUnformat / referenceInit / referenceElement / referenceValue` | 参照弹窗 |
| 多选参照 | `multiReferenceFormat / multiReferenceUnformat / multiReferenceInit / multiReferenceElement / multiReferenceValue` | 多选参照 |
| 布尔显示 | `checkboxFormat / checkboxUnformat` | 是/否标签显示 |
| 日期时间 | `dateFormat / dateUnformat / dateInit / dateElement / dateValue` | 日期、时间、年月、年份 |
| 标签 | `tagInit / tagElement / tagValue` | Tag 录入 |
| 富文本 | `richtextFormat / richtextUnformat / richtextInit / richtextElement / richtextValue` | 富文本编辑 |
| 数学公式 | `latexFormat / latexUnformat / latexInit / latexElement / latexValue` | MathQuill 公式 |
| HTML 转义 | `htmlEncodeFormat` | 安全输出文本 |

## 5.3 自定义列配置示例

### 5.3.1 参照列

```js
{
    name: "Supplier",
    label: "供应商",
    editable: true,
    formatter: $.jqgrid_custom.referenceFormat,
    unformat: $.jqgrid_custom.referenceUnformat,
    edittype: "custom",
    editoptions: {
        custom_element: $.jqgrid_custom.referenceElement,
        custom_value: $.jqgrid_custom.referenceValue,
        otherOptions: {
            label: "供应商",
            colUid: "Supplier",
            refType: "Data",
            refWhere: ""
        }
    },
    dataInit: $.jqgrid_custom.referenceInit
}
```

### 5.3.2 日期列

```js
{
    name: "StartDate",
    label: "开始日期",
    editable: true,
    formatter: $.jqgrid_custom.dateFormat,
    unformat: $.jqgrid_custom.dateUnformat,
    edittype: "custom",
    editoptions: {
        custom_element: $.jqgrid_custom.dateElement,
        custom_value: $.jqgrid_custom.dateValue,
        otherOptions: {
            ctype: "date",
            format: "Y-mm-dd"
        }
    },
    dataInit: $.jqgrid_custom.dateInit
}
```

### 5.3.3 附件列

```js
{
    name: "Annex",
    label: "附件",
    editable: true,
    formatter: $.jqgrid_custom.fileFormat,
    unformat: $.jqgrid_custom.fileUnformat,
    edittype: "custom",
    editoptions: {
        custom_element: $.jqgrid_custom.fileElement,
        custom_value: $.jqgrid_custom.fileValue,
        otherOptions: {
            allowSuffix: ["doc", "docx", "pdf"],
            fileCount: 5
        }
    },
    dataInit: $.jqgrid_custom.fileInit
}
```

## 6. `$.jqgrid_custom_validate` 自定义校验器

| 方法 | 说明 | 返回约定 |
| --- | --- | --- |
| `mobile(value)` | 手机号校验 | `[true, ""]` 或 `[false, "请输入正确的手机号"]` |
| `gtZero(value, label)` | 必须大于 0 | `[boolean, message]` |
| `notNullUnique(value, label, index, colmodel, rowid)` | 必填且唯一，兼容服务端与客户端重复检测 | `[boolean, message]` |
| `nullUnique(value, label, index, colmodel, rowid)` | 可空但若填写则必须唯一 | `[boolean, message]` |

示例：

```js
$grid.setEditRule("Mobile", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.mobile
});

$grid.setEditRule("Code", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.notNullUnique
});
```

## 7. `$.jqgrid_search` 高级查询面板控件初始化器

这些方法主要给高级查询面板或工具栏搜索控件使用。

| 方法 | 说明 |
| --- | --- |
| `numberInit(elem)` | 数字输入 |
| `datetimeInit(elem)` | 日期时间选择 |
| `dateInit(elem)` | 日期选择 |
| `timeInit(elem)` | 时间选择 |
| `ymInit(elem, options)` | 年月选择 |
| `yearInit(elem)` | 年份选择 |
| `comboboxInit(elem)` | 多选下拉初始化 |
| `multiComboboxValue(elem, oper)` | 多选下拉取值 |

示例：

```js
$("#gs_StartDate").each(function () {
    $.jqgrid_search.dateInit(this);
});
```

## 8. 常见组合用法

### 8.1 标准列表页

```js
var $grid = $("#grid-user");

$grid.registerDestroy();
$grid.registerAutoWidth("mainTabs", "tab-user");
$grid.initDefaultToolbar(true, "高级查询", true, "刷新", true);
$grid.initSimpleSearchButton("快速搜索");
$grid.initAddButton("新增");
$grid.initEditButton("编辑");
$grid.initDeleteButton("删除");
$grid.initViewButton("查看");
```

### 8.2 行内编辑子表

```js
var $grid = $("#grid-orderitem");

$grid.initInlineNavToolbar(true, true, true, true, true, true, false);

$grid.onInlineEditRowEvent(function (obj, rowid) {
    $grid.setEditRule("Quantity", {
        required: true,
        custom: true,
        custom_func: $.jqgrid_custom_validate.gtZero
    });
});

$grid.onInlineAfterSaveRowEvent(function (obj, rowid, res) {
    console.log("saved", rowid, res);
});
```

### 8.3 查询当前选中数据并导出

```js
var rows = $grid.getSelectedRows();
if (!rows) {
    return;
}

$grid.initExportExcelButton("导出 Excel");
$grid.initExportFileButton("导出附件");
```

## 9. 使用建议

1. 业务页优先调用 `$.fn` 方法，不要直接拼 `jqGrid('setGridParam', ...)`，这样更容易复用项目约定。
2. 需要动态改校验时，优先用 `setEditRule` 和 `$.jqgrid_custom_validate`。
3. 需要特殊列编辑器时，优先复用 `$.jqgrid_custom` 已提供的组件族。
4. `showFormDialog()` 已经封装了主表、子表、上一条/下一条和保存逻辑，普通页面不建议重复造轮子。
5. `globalLoadComplete()`、`globalGridComplete()` 更偏框架内部使用，业务页通常只需要绑定 `onLoadCompleteEvent()` / `onGridCompleteEvent()`。

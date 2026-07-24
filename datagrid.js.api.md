# `dataGrid.js` jqGrid 扩展 API

## 1. 文档范围

本文档对应源码：

- `samples/Eis.WebHost/wwwroot/Scripts/Controls/dataGrid.js`

该脚本在 jqGrid 基础上提供以下能力：

1. 统一的请求序列化与默认配置；
2. 面向 jqGrid 实例的布局、数据、行内编辑、查询和工具栏扩展；
3. 通用表单弹窗、业务操作按钮和生命周期事件绑定；
4. 单元格格式化器、行内编辑器、输入清空按钮和高级搜索控件；
5. 常用数据校验器。

本文只说明可复用 API。文档底部的全局 DOM 观察器和附件、参照链接等事件委托属于内部行为，不作为调用接口展开。

## 2. 调用约定

### 2.1 jqGrid 实例方法

`$.fn.extend(...)` 中的方法通过 jqGrid 的 jQuery 对象调用：

```js
var $grid = $("#grid-user");

$grid.autoWidth();
$grid.refresh();
$grid.deleteSelectedRows();
```

除非某个方法明确写明返回 jQuery 对象，否则它们主要执行操作，不应依赖链式返回值。

### 2.2 常用数据约定

| 名称 | 含义 |
| --- | --- |
| `rowid` | jqGrid 行 ID，不一定等同于业务主键。 |
| `id` / `fid` | 行数据中来自业务接口的主键或业务标识。删除、表单等业务操作会使用它们。 |
| `colName` / `columnName` | `colModel` 中定义的列名。 |
| `postData.query` | 当前 Grid 的后端查询模型，通常包含 `table`、`columns`、`filters` 等字段。 |
| `initData` | 新增或复制时写入表单、子表的默认字段值。 |
| `filters` | jqGrid 查询条件对象；`search()` 将它序列化到 `postData.filters`。 |

### 2.3 自定义编辑器钩子

`$.jqgrid_custom` 按命名约定提供 jqGrid formatter 和自定义编辑器钩子：

| 命名形式 | jqGrid 配置位置 | 参数 | 用途 |
| --- | --- | --- | --- |
| `xxxFormat(cellValue, options, rowObject)` | `formatter` | 原始值、jqGrid 上下文、当前行数据 | 生成单元格展示 HTML。 |
| `xxxUnformat(cellValue, options, cellObject)` | `unformat` | 展示值、jqGrid 上下文、单元格 DOM | 从展示单元格还原提交值。 |
| `xxxInit(elem, options)` | `editoptions.dataInit` | 编辑器 DOM、编辑配置 | 在编辑器创建后初始化第三方控件。 |
| `xxxElement(value, editOptions)` | `editoptions.custom_element` | 初始值、列编辑配置 | 创建自定义编辑器 DOM。 |
| `xxxValue(elem, oper, value)` | `editoptions.custom_value` | 编辑器 DOM、`get`/`set` 操作、设置值 | 读取或写入编辑器值。 |

`options` 的具体字段取决于 jqGrid 调用位置；组件需要的附加配置通常放在 `editoptions.otherOptions` 中。

## 3. jqGrid 默认扩展

脚本会设置以下 jqGrid 默认值：

| 配置 | 值 | 说明 |
| --- | --- | --- |
| `mtype` | `"post"` | Grid 请求默认使用 POST。 |
| `ajaxGridOptions.contentType` | `"application/json; charset=utf-8"` | 请求体使用 JSON。 |
| `serializeGridData(postData)` | 函数 | 深拷贝请求数据；若 `postData.filters` 是 JSON 字符串，则先还原成对象，再序列化整个请求体。 |

### `serializeGridData(postData)`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `postData` | `Object` | jqGrid 即将提交的请求数据。 |

返回 `string`：可直接作为请求体发送的 JSON 字符串。

## 4. Grid 实例扩展 `$.fn`

### 4.1 生命周期和尺寸适配

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `gridDestroy()` | 无 | `jQuery` | 销毁当前 jQuery 集合中的全部 jqGrid 实例。 |
| `registerDestroy()` | 无 | 无 | 注册一次 `ajaxloadstart.page` 监听；触发时卸载 Grid 并清理 `.ui-jqdialog`。 |
| `autoWidth()` | 无 | 无 | 读取 jqGrid 外层容器宽度，并异步调用 `setGridWidth`。 |
| `customColumnSet()` | 无 | 无 | 监听列重排、列宽调整；停顿 3 秒后把列宽配置保存到服务端。 |
| `registerAutoWidth(tabControl, tabItem)` | `tabControl?: string`、`tabItem?: string` | 无 | 监听窗口缩放、侧栏状态、Tab 显示和 Widget 全屏，并执行 `autoWidth()`。 |

```js
$grid.registerDestroy();
$grid.registerAutoWidth("main-tabs", "user-tab");
$grid.customColumnSet();
```

### 4.2 行内编辑和批量保存

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `saveGridData()` | 无 | `boolean` | 保存所有 `editable="1"` 的行；全部成功时返回 `true`。 |
| `saveSubgridRow(rowid)` | `rowid: string` | `[boolean, data, string]` | 保存指定行。返回依次为成功状态、服务端响应数据、内部行 ID。新增行会附带 `oper: "add"`。 |
| `getRowNum(rowid)` | `rowid: string` | `number` | 获取 jqGrid 内部行索引。 |
| `hasEditableRow()` | 无 | `boolean` | 是否存在编辑状态的行。 |
| `getRowidByValue(columnName, targetValue, isRef = false)` | 列名、目标值、是否参照列 | `string \| null` | 在客户端行数据中查找首个匹配行。参照列按 `{ refId, refName }` 读取。 |
| `batchEdit(callback)` | `callback?(rowid)` | 无 | 让全部行进入编辑状态；每行编辑后执行可选回调。 |
| `batchSave()` | 无 | 无 | 保存所有行，并自动区分新增和编辑操作。 |
| `batchCancel()` | 无 | 无 | 恢复所有行，取消行内编辑。 |

```js
$grid.batchEdit(function (rowid) {
    $grid.setCellValue(rowid, "Status", "Enabled");
});

if (!$grid.saveGridData()) {
    $.warningMsg("请处理未通过的行校验");
}
```

### 4.3 行、列和单元格操作

#### 列显示、统计和删除

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `hideGridCol(...cols)` | 一个或多个列名 | 无 | 隐藏指定列。 |
| `showGridCol(...cols)` | 一个或多个列名 | 无 | 显示指定列。 |
| `records()` | 无 | `number` | 返回 jqGrid `records` 参数。 |
| `removeAllRows()` | 无 | 无 | 只移除客户端行。新建行会恢复编辑状态，不发送删除请求。 |
| `deleteAllRows()` | 无 | 无 | 删除全部行；已持久化行通过服务端接口删除，临时行只在客户端移除。 |
| `deleteSelectedRows()` | 无 | 无 | 弹出确认框后删除当前选中行，成功后刷新 Grid。 |
| `setRowStyle(rowid, className)` | 行 ID、CSS 类名 | 无 | 为指定行追加 CSS 类。 |

#### 行数据、合计和遍历

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `sum(...cols)` | 一个或多个列名 | `Object \| undefined` | 使用 `Decimal` 计算各数值列的合计。未提供列名时提示并返回 `undefined`。 |
| `getAllRowids()` | 无 | `string[]` | 获取当前客户端的全部行 ID。 |
| `getAllRows()` | 无 | `Object[]` | 获取客户端加载的全部行数据。 |
| `eachRow(callback)` | `callback?(rowData, rowid)` | 无 | 遍历每个客户端行。 |
| `formatRowData(callback)` | `callback?(rowData, rowid)` | 无 | 由回调返回待更新字段，并批量调用 `setRowData`。 |
| `initOperColumnMenu(operCallback, otherCallback)` | `operCallback?(rowData, rowid)`、`otherCallback?(rowData, rowid)` | 无 | 重绘操作列 `oper`，并合并其他列的格式化数据。 |
| `setMaxHeight()` | 无 | 无 | 已废弃兼容入口，当前为空实现。 |

#### 单元格读取、写入和列规则

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `cellCtrl(rowid, colName, isRef)` | 行 ID、列名、是否参照列 | `jQuery` | 获取编辑状态单元格；参照列时返回内部 `input`。 |
| `getCellValue(rowid, colName, isRef?)` | 行 ID、列名、是否参照列 | `*` | 编辑状态从控件读取，否则从行数据读取。参照列返回 `{ refId, refName }`。 |
| `setCellValue(rowid, colName, colValue)` | 行 ID、列名、值或 `{ refId, refName }` | 无 | 写入编辑控件并触发 `change`。 |
| `setRowCellValue(rowid, rowData)` | 行 ID、`{ 列名: 值 }` | 无 | 批量写入一行的多个编辑单元格。 |
| `setEditRule(columnName, editRule)` | 列名、`editrules` 增量 | 无 | 深度合并指定列的 `editrules`。 |
| `setSearchRule(columnName, searchoptions)` | 列名、搜索配置增量 | 无 | 合并指定列的 `searchoptions`。 |
| `setInitData(initData)` | `{ 列名: 默认值 }` | 无 | 设置 Grid `initData`，同时更新每列的 `editoptions.defaultValue`。 |
| `setSummaryData(summaryData)` | `{ 列名: 汇总值 }` | 无 | 合并并设置 `footerData`。 |

```js
$grid.setInitData({ Status: "Draft", Quantity: 1 });
$grid.setEditRule("Quantity", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});

$grid.setCellValue(rowid, "Customer", {
    refId: "customer-fid",
    refName: "示例客户"
});
```

### 4.4 选择、查询和刷新

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `getSelectedRows()` | 无 | `Object[] \| null` | 返回选中行数组，兼容单选和多选；无选择时提示并返回 `null`。 |
| `getSelectedRow()` | 无 | `Object \| null` | 返回单个选中行；无选择时提示并返回 `null`。 |
| `refresh()` | 无 | 无 | 保留当前条件并重新加载 Grid 数据。 |
| `search(filters)` | jqGrid Filter Toolbar 条件对象 | 无 | 将 `filters` 序列化到 `postData.filters`，从第一页重新查询。 |
| `reload(filters?)` | 查询过滤条件 | 无 | 可选地覆盖 `postData.query.filters`，从第一页重新查询。 |
| `showQuickSearchbar()` | 无 | 无 | 初始化 jqGrid Filter Toolbar。 |
| `globalLoadComplete()` | 无 | 无 | 内部加载完成钩子：初始化分页按钮提示框。 |
| `globalGridComplete()` | 无 | 无 | 内部绘制完成钩子：调整移动端导航栏并触发宽度重算。 |

`search()` 和 `reload()` 的条件位置不同：前者写入 `postData.filters`，后者写入 `postData.query.filters`。调用时应与后端查询接口的约定保持一致。

### 4.5 分页栏和工具栏

#### 通用按钮与默认工具栏

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `addPagerButton(position, caption, title, id, icons, callback)` | 位置、文本、提示、局部 ID、Ace 图标类、点击回调 | `jQuery` | 在分页栏添加按钮。实际 DOM ID 会自动加上 Grid ID 前缀，并同步到移动端操作菜单。 |
| `initDefaultToolbar(search, searchTitle, refresh, refreshTitle, queryProgram)` | 是否显示查询/刷新、各自提示、是否启用常用查询 | 无 | 初始化 jqGrid 默认导航栏和高级查询窗口；可在查询窗口中保存、加载常用查询方案。 |
| `initInlineNavToolbar(hasadd, hasedit, hasdelete, hasbatchedit, hassave, hascopy, hasimport)` | 各功能开关 | 无 | 初始化行内新增、编辑、删除、保存、取消、复制、批量编辑和导入工具栏。 |

`initInlineNavToolbar` 的布尔参数依次控制：新增、编辑、删除、行内批量编辑、保存/取消、复制、Excel 导入。

#### 业务操作按钮

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `initViewButton(title, callback?, allowViewEdit?)` | 标题、表单加载回调、查看态可否切换编辑 | 添加只读查看按钮。 |
| `initSimpleSearchButton(title)` | 按钮提示 | 添加快速搜索栏开关。 |
| `initImportButton(title)` | 标题 | 添加 Excel 导入向导；导入成功后刷新 Grid。 |
| `initExportExcelButton(title)` | 标题 | 添加 Excel 导出向导；可选择字段和导出范围。 |
| `initExportWordButton(title, bid)` | 标题、模板附件或业务标识 | 添加 Word 模板导出向导。 |
| `initPrintButton(title)` | 标题 | 添加打印按钮，按当前查询条件调用报表或模板打印接口。 |
| `initChartButton(title)` | 标题 | 添加图表分析按钮并传递当前查询条件。 |
| `initTrackHistoryButton(title)` | 标题 | 添加当前选中实体的追溯历史入口。 |
| `initDeleteButton(title)` | 按钮提示 | 添加删除当前选中行的按钮。 |
| `initEditButton(title, callback?)` | 标题、表单加载回调 | 添加普通表单编辑按钮。 |
| `initBatchEditButton(title)` | 标题 | 添加复杂表单批量编辑按钮，不同于行内批量编辑。 |
| `initAddButton(title, callback?)` | 标题、表单加载回调 | 添加使用 `initData` 的新增按钮。 |
| `initCopyButton(title)` | 标题 | 添加复制按钮；从服务端读取主表、子表复制数据后打开新增表单。 |

### 4.6 通用表单对话框

#### `showFormDialog(title, icon, rd, fs, initData, initFormDataCallback, allowViewEdit)`

打开支持主子表加载、保存和记录切换的通用数据表单。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 表单弹窗标题。 |
| `icon` | `string` | 标题使用的 Font Awesome 图标类名，例如 `"fa fa-pencil"`。 |
| `rd` | `Object \| null` | 当前行数据；新增时传入 `null`。 |
| `fs` | `"add" \| "edit" \| "view"` | 表单状态。 |
| `initData` | `Object` | 新增或复制时预填的默认数据。 |
| `initFormDataCallback` | `Function?` | 表单数据加载完成后的初始化回调。 |
| `allowViewEdit` | `boolean?` | 查看状态下是否允许切换为编辑状态。 |

该方法通常由 `initAddButton`、`initEditButton`、`initViewButton` 和 `initCopyButton` 调用。业务页面仅在需要自定义弹窗流程时直接调用。

### 4.7 生命周期事件快捷绑定

以下方法均会先解除同名监听，再绑定新回调，避免页面重载或重复初始化造成重复触发。

| 方法 | 回调参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `onBeforeRequest(callback)` | 无 | `jQuery` | 请求前。 |
| `onLoadCompleteEvent(callback)` | `(event, data)` | `jQuery` | 数据加载完成。 |
| `onSelectRow(callback)` | `(event, rowid, selected, originalEvent)` | `jQuery` | 单行选择状态变更。 |
| `onSelectAll(callback)` | `(event, rowids, selected)` | `jQuery` | 全选或取消全选。 |
| `onDblclickRow(callback)` | `(event, rowid, rowIndex, columnIndex, originalEvent)` | `jQuery` | 双击行。 |
| `onBeforeCopy(callback)` | `(copyData)` | `jQuery` | 行复制前。 |
| `onGridCompleteEvent(callback)` | jqGrid 原始事件参数 | `jQuery` | Grid 绘制完成。 |
| `onInlineBeforeAddRowEvent(callback)` | 无 | `jQuery` | 行内新增前。 |
| `onInlineEditRowEvent(callback)` | `(event, rowid, editOptions)` | `jQuery \| undefined` | 行进入编辑态；空集合时返回 `undefined`。 |
| `onInlineAfterSaveRowEvent(callback)` | `(event, rowid, response, temporaryData, options)` | `jQuery` | 行内保存完成。 |
| `onInlineAfterDeleteRowEvent(callback)` | `(event, rowid)` | `jQuery` | 行内删除完成。 |
| `onInlineInputChangeEvent(callback)` | `(event, rowid, colName, value, $input)` | `jQuery` | 行内输入值变更。 |

```js
$grid
    .onBeforeRequest(function () {
        $.showLoading();
    })
    .onLoadCompleteEvent(function (_event, data) {
        $.hideLoading();
        console.log("当前页数据：", data);
    })
    .onDblclickRow(function (_event, rowid) {
        console.log("双击行：", rowid);
    });
```

## 5. 自定义行内编辑组件 `$.jqgrid_custom`

### 5.1 输入清空和校验提示辅助方法

| 方法 | 参数 | 返回 | 说明 |
| --- | --- | --- | --- |
| `validationCell(elem, errmsg, irow, icol)` | 输入控件、错误消息、显示行号、列索引 | 无 | 在单元格显示错误样式和错误消息；用户再次输入时自动清除。 |
| `clearQuickSearchbar(stype, elem, value)` | 搜索类型、搜索控件、原始值 | 无 | 清空普通或多选快速搜索控件。`stype`、`value` 为兼容 jqGrid 回调而保留。 |
| `canUseInlineClear($input)` | 输入控件 | `boolean` | 判断控件是否适合附加清空按钮。 |
| `resolveInlineClearHost($input, options = {})` | 输入控件、可选宿主配置 | `jQuery` | 返回或创建清空按钮挂载容器。`options.host` 可指定宿主。 |
| `hasInlineClearValue($input, options = {})` | 输入控件、可选 `hasValue` 配置 | `boolean` | 判断当前是否存在可清空的值。 |
| `updateInlineClearState($input, options = {})` | 输入控件、配置覆盖 | 无 | 根据当前值和禁用状态更新清空按钮显示状态。 |
| `clearInlineInput($input, options = {})` | 输入控件、清空配置 | 无 | 清空输入和必要的关联隐藏字段，触发 `input`、`change`。 |
| `ensureInlineClear($input, options = {})` | 输入控件、清空配置 | `jQuery` | 初始化可重用清空按钮。支持 `host`、`iconClass`、`onClear`、`events`、`clearHiddenSibling`。 |
| `initInlineClearRow(grid, rowid)` | Grid 对象或 DOM、行 ID | 无 | 为指定行内适用的可见输入控件批量启用清空按钮。 |

### 5.2 内置组件索引

下表中的 `Format`、`Unformat`、`Init`、`Element`、`Value` 对应“[2.3 自定义编辑器钩子](#23-自定义编辑器钩子)”中的通用参数与使用位置。

| 组件 | 可用方法 | 行为与值约定 |
| --- | --- | --- |
| 图标 | `iconFormat`、`iconUnformat`、`iconInit`、`iconElement`、`iconValue` | 显示并选择 Ace 图标 CSS 类名；编辑框为只读输入，点击后打开图标选择器。 |
| 颜色 | `colorFormat`、`colorUnformat`、`colorInit`、`colorElement`、`colorValue` | 展示为色块，编辑时使用 Colorpicker，提交颜色字符串。 |
| 评分 | `ratingFormat`、`ratingUnformat`、`ratingInit`、`ratingElement`、`ratingValue` | 使用 Raty 渲染与编辑评分，提交评分数值。 |
| 密码 | `passwordFormat`、`passwordUnformat` | 始终展示为 `******`；反格式化不回填密码。 |
| 多选下拉 | `multiComboboxFormat`、`multiComboboxUnformat`、`multiComboboxInit`、`multiComboboxElement`、`multiComboboxValue` | 将逗号分隔的代码值与显示文本互转；`otherOptions` 可提供级联字段和选项数据。 |
| 附件上传 | `fileFormat`、`fileUnformat`、`fileInit`、`fileElement`、`fileValue` | 将附件 ID 渲染为预览链接；编辑时使用附件选择控件。 |
| 范围滑块 | `sliderInit` | 读取 `otherOptions` 初始化 jRange。 |
| 数值微调 | `numberInit` | 读取 `otherOptions` 初始化 TouchSpin。 |
| 图片 | `imageFormat`、`imageUnformat`、`imageInit`、`imageElement`、`imageValue` | 展示缩略图；编辑时使用附件控件，提交图片 URL。 |
| 省市区 | `cityInit` | 将输入控件初始化为省市区联动选择器。 |
| 多语言 | `multilangFormat`、`multilangUnformat`、`multilangInit`、`multilangElement`、`multilangValue` | 展示多语言内容；编辑时返回语言项集合。 |
| 单选参照 | `referenceFormat`、`referenceUnformat`、`referenceInit`、`referenceElement`、`referenceValue` | 展示参照名称；编辑值为 `{ refId, refName }`。 |
| 多选参照 | `multiReferenceFormat`、`multiReferenceUnformat`、`multiReferenceInit`、`multiReferenceElement`、`multiReferenceValue` | 展示多个参照名称；隐藏输入框维护参照 ID 集合。 |
| 布尔 | `checkboxFormat`、`checkboxUnformat` | 将 `1`/`0` 或布尔字符串显示为“是 / 否 / 未设置”。 |
| 日期时间 | `dateFormat`、`dateUnformat`、`dateInit`、`dateElement`、`dateValue` | 支持日期、时间、日期时间、年月和年份；日期时间会在秒级时间戳与文本间转换。 |
| 标签 | `tagInit`、`tagElement`、`tagValue` | 使用标签录入控件，提交当前标签文本。 |
| 富文本 | `richtextFormat`、`richtextUnformat`、`richtextInit`、`richtextElement`、`richtextValue` | 使用 Ace WYSIWYG，直接保留 HTML 内容。 |
| LaTeX | `latexFormat`、`latexUnformat`、`latexInit`、`latexElement`、`latexValue` | 使用 MathQuill 渲染与编辑公式，通过 `data-latex` 保存源码。 |
| HTML 转义 | `htmlEncodeFormat` | 使用 `$.jgrid.htmlEncode` 输出安全文本。 |

### 5.3 组件配置示例

```js
{
    name: "Color",
    label: "颜色",
    formatter: $.jqgrid_custom.colorFormat,
    unformat: $.jqgrid_custom.colorUnformat,
    editable: true,
    edittype: "custom",
    editoptions: {
        custom_element: $.jqgrid_custom.colorElement,
        custom_value: $.jqgrid_custom.colorValue,
        dataInit: $.jqgrid_custom.colorInit
    }
}
```

日期时间列示例：

```js
{
    name: "CreateDate",
    label: "创建时间",
    formatter: $.jqgrid_custom.dateFormat,
    unformat: $.jqgrid_custom.dateUnformat,
    editable: true,
    edittype: "custom",
    editoptions: {
        custom_element: $.jqgrid_custom.dateElement,
        custom_value: $.jqgrid_custom.dateValue,
        dataInit: $.jqgrid_custom.dateInit,
        otherOptions: { format: "Y-mm-dd HH:ii:ss" }
    }
}
```

## 6. 自定义校验器 `$.jqgrid_custom_validate`

校验器遵循 jqGrid 自定义校验返回格式：`[isValid, message]`。

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `mobile(value)` | 手机号文本 | 校验中国大陆 11 位手机号；忽略输入中的空白字符。 |
| `gtZero(value, label)` | 数值、字段显示名称 | 校验数值必须大于 0。 |
| `notNullUnique(value, label, index, colmodel, rowid)` | 值、显示名称、列索引、列配置、行 ID | 校验必填且唯一；同时检查服务端和客户端现有行。 |
| `nullUnique(value, label, index, colmodel, rowid)` | 值、显示名称、列索引、列配置、行 ID | 允许空值；有值时校验服务端和客户端唯一性。 |

```js
{
    name: "Mobile",
    editable: true,
    editrules: {
        custom: true,
        custom_func: $.jqgrid_custom_validate.mobile
    }
}
```

## 7. 高级搜索控件 `$.jqgrid_search`

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `numberInit(elem)` | 搜索输入框 | 将输入类型设为 `number`。 |
| `datetimeInit(elem, options)` | 输入框、搜索列配置 | 初始化带时间精度的日期范围搜索。显示格式优先读取 `options.attr.dateformat`。 |
| `dateInit(elem, options)` | 输入框、搜索列配置 | 初始化日期范围搜索。显示格式优先读取 `options.attr.dateformat`。 |
| `timeInit(elem)` | 搜索输入框 | 初始化时间选择器。 |
| `ymInit(elem, options)` | 输入框、搜索列配置 | 初始化年月选择器。 |
| `yearInit(elem)` | 搜索输入框 | 初始化年份选择器。 |
| `comboboxInit(elem)` | 搜索输入框 | 初始化多选下拉搜索控件。 |
| `multiComboboxValue(elem, oper)` | 输入框、`get`/`set` 操作 | `oper === "get"` 时返回逗号拼接的选中值；其他操作不返回值。 |

日期范围控件会在可用时使用 DateRangePicker；不满足条件时回退到 DateTimePicker。用户应用或取消范围时，控件会触发 `change`，由 jqGrid 搜索流程继续处理。

## 8. 接入建议

1. **先初始化 Grid，再注册扩展。** `autoWidth()`、工具栏初始化和事件绑定都假定当前元素已是 jqGrid 实例。
2. **区分 `rowid` 与业务主键。** 行内编辑使用 `rowid`；业务删除、表单加载和复制通常依赖行数据中的 `id` 或 `fid`。
3. **参照列使用对象值。** `setCellValue()` 写入参照列时传入 `{ refId, refName }`，不要只写显示名称。
4. **自定义编辑器成组配置。** 需要编辑的复杂列应同时配置 `formatter`、`unformat`、`custom_element`、`custom_value` 和 `dataInit`。
5. **复用事件绑定器。** 使用 `onLoadCompleteEvent()` 等快捷方法替代直接重复 `.on(...)`，以免同名监听累积。

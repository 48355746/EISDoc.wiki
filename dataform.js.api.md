# `dataForm.js` 接口文档

## 1. 说明

本文根据以下源码整理：

- `samples/Eis.WebHost/wwwroot/Scripts/Controls/dataForm.js`
- `samples/Eis.WebHost/Areas/Basis/Views/Component/DataForm.cshtml`（表单及子表整体加载完成通知）
- `samples/Eis.WebHost/wwwroot/Scripts/Controls/dataGrid.js`（子表首次加载完成标记）
- `src/Eis.AspNetCore/Controls/DataForm/Template/FormJavaScript.tt`、`FormViewJavascript.tt`（编辑、查看表单的初始化）

整理范围包含：

1. `jquery.validate` 自定义校验器
2. 动态表单校验规则扩展方法
3. 表单整体操作方法
4. 字段/控件操作方法
5. 子表与复合表单联控方法
6. 参照、附件、富文本、图片等复杂组件方法
7. 全局事件委托

本文主要总结 `dataForm.js` 里对外可直接调用的接口，按"用途相近"分组，而不是按源码先后顺序展开。

## 2. 分类总览

按用途看，`dataForm.js` 的接口大致分成 10 组：

1. `jquery.validate` 自定义校验器
2. 动态校验规则扩展
3. 表单整体操作
4. 控件注册（批量初始化）
5. 表单字段与局部控件操作
6. 表单生命周期事件
7. 单控件 UI 与交互增强
8. 子表页签与复合表单联控
9. 高级组件与弹窗能力
10. 全局事件委托

## 3. `jquery.validate` 自定义校验器

这一组不是 `$.fn` 方法，而是通过 `$.validator.addMethod(...)` 注册到 `jquery.validate` 里的规则名。

### 3.1 字节长度与命名格式

| 规则名 | 说明 |
| --- | --- |
| `chineseByteLength` | 按中英文混合字节长度校验，中文计 2 字节，参数为最大字节数 |
| `dbname` | 数据库命名规范，要求首字母大写、由字母数字组成、最长 23 位 |
| `pinyin` | 拼音格式校验，只允许英文字母和空格 |

示例：

```js
$("#TableName").rules("add", {
    dbname: true
});

$("#SpellName").rules("add", {
    pinyin: true
});

$("#Remark").rules("add", {
    chineseByteLength: 200
});
```

### 3.2 日期比较规则

| 规则名 | 说明 |
| --- | --- |
| `gtdate` | 当前日期必须大于目标日期 |
| `gedate` | 当前日期必须大于等于目标日期 |
| `ltdate` | 当前日期必须小于目标日期 |
| `ledate` | 当前日期必须小于等于目标日期 |

参数为目标日期控件的 jQuery 选择器（如 `"#StartDate"`）或具体日期字符串。

### 3.3 数值比较规则

| 规则名 | 说明 |
| --- | --- |
| `gt` | 当前值必须大于目标值 |
| `ge` | 当前值必须大于等于目标值 |
| `lt` | 当前值必须小于目标值 |
| `le` | 当前值必须小于等于目标值 |
| `eq` | 当前值必须等于目标值（数值比较，`/空` 按 `0` 处理） |

参数为目标控件选择器或具体数值。

### 3.4 业务格式规则

| 规则名 | 说明 |
| --- | --- |
| `checkAnnex` | 同步请求后端，校验指定 `bid` 是否已存在上传的附件记录 |
| `phoneCN` | 中国大陆手机号校验（`1[3-9]xxxxxxxxx`） |
| `identityCard` | 15 位或 18 位居民身份证号校验 |

### 3.5 全局默认配置

`$.validator.setDefaults(...)` 在文件内已统一设置以下默认行为（无需业务层重复配置）：

- 错误元素为 `<div class="error">`
- 错误状态给最近的 `.ctrlcontainer` 添加 `has-error` 类
- 兼容 `select2`、`chosen`、`checkbox/radio`、`fap-tags` 等控件的错误提示定位

## 4. 动态校验规则扩展

这一组方法通常挂在单个字段控件上，返回 `this`，支持链式调用。

常见调用方式：

```js
var $frm = $("#frm-user");

$frm.fieldCtrl("Age").addGtRule(18, "年龄必须大于18");
$frm.fieldCtrl("ConfirmPassword").addEqualToRule("#Password", "两次密码输入不一致");
```

### 4.1 格式与等值规则

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addPinYinRule()` | 无 | 添加拼音格式校验 |
| `addEqualToRule(targetId, message)` | `string`, `string` | 添加与目标控件全等校验（如确认密码） |
| `addDbNameRule()` | 无 | 添加数据库命名规则校验 |

### 4.2 日期比较规则

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addGtDateRule(obj, message)` | `string`, `string` | 当前日期必须大于目标日期 |
| `addGeDateRule(obj, message)` | `string`, `string` | 当前日期必须大于等于目标日期 |
| `addLtDateRule(obj, message)` | `string`, `string` | 当前日期必须小于目标日期 |
| `addLeDateRule(obj, message)` | `string`, `string` | 当前日期必须小于等于目标日期 |

### 4.3 数值比较规则

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addGtRule(obj, message)` | `string\|number`, `string` | 当前值必须大于目标值 |
| `addGeRule(obj, message)` | `string\|number`, `string` | 当前值必须大于等于目标值 |
| `addLtRule(obj, message)` | `string\|number`, `string` | 当前值必须小于目标值 |
| `addLeRule(obj, message)` | `string\|number`, `string` | 当前值必须小于等于目标值 |
| `addEqRule(targetId, message)` | `string\|number`, `string` | 当前值必须等于目标值（数值语义） |

### 4.4 必填与附件规则

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addFileRequiredRule(uid, message)` | `string`, `string` | 给附件控件添加必传校验，并补必填红星 |
| `addRequiredRule(message)` | `string` | 通用必填规则；附件控件会自动走附件必填逻辑 |
| `removeValidationRule(ruleName?)` | `string?` | 移除指定规则或全部规则，并清理红星/错误态 |

示例：

```js
$frm.fieldCtrl("EndDate").addRequiredRule("结束日期不能为空");
$frm.fieldCtrl("Amount").addGtRule(0, "金额必须大于0");
$frm.fieldCtrl("Annex").addFileRequiredRule($frm.fieldCtrl("Annex").val(), "请上传附件");

// 隐藏时移除校验，防止表单无法提交
$frm.fieldCtrl("StopReason").removeValidationRule("required");
// 不传参数则移除全部规则
$frm.fieldCtrl("StopReason").removeValidationRule();
```

## 5. 表单整体操作

这一组方法通常挂在表单对象上，例如：

```js
var $frm = $("#frm-user");
```

### 5.1 校验与数据收集

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `validateForm()` | `boolean` | 校验整张表单，临时解禁 `disabled/readonly` 控件参与校验，校验失败后恢复控件状态 |
| `collectionFromData()` | `object \| false` | 收集完整提交对象，包含主表、子表和防伪令牌；子表数据收集失败返回 `false` |
| `getFormData()` | `object` | 只收集主表发生变化的数据（增量收集） |
| `formDataHasChanged()` | `boolean` | 基于 DOM 原生 `defaultValue/defaultChecked` 检测整张表单是否有脏数据 |

说明：

1. `getFormData()` 对富文本、复选框组、多选参照、数字步进器、单选框组做了特殊处理。
2. `collectionFromData()` 内部会继续调用子表数据收集（`collectionSubGridDatas()`）。
3. `formDataHasChanged()` 直接操作原生 DOM，适合轻量级离开拦截判断，不依赖校验框架。

### 5.2 保存与暂存

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `formSave(allowTip?)` | `boolean = true` | `object \| false` | 完整保存流程，包含校验、拦截、脏数据判断、子表保存、Ajax 保存 |
| `temporarySave(afterSaveCallback?)` | `function?` | `boolean` | 暂存表单，绕过严格必填流程，适合草稿箱 |

`formSave()` 内部流程：

1. 临时解禁 `disabled/readonly` 控件
2. 调用 `$.fn.valid()` 校验，失败则恢复控件并返回 `false`
3. 调用 `collectionFromData()` 收集数据
4. 触发 `formBeforeValideEvent`（返回 `false` 则中断）
5. 脏数据判断（主表 + 子表），无变化则直接返回 `{ success: true, nochange: true }`
6. 调用 `saveSubGrid()` 保存子表，失败则恢复控件状态、触发 `formSubGridValidationFailedEvent` 并返回 `false`
7. 触发 `formBeforeSaveEvent`（返回 `false` 则中断）
8. 同步 Ajax POST `/basis/api/core/saveform`，成功后触发 `formAfterSaveEvent`

示例：

```js
var result = $frm.formSave();
if (result && result.success) {
    console.log("保存成功", result.data);
}

$frm.temporarySave(function (rv) {
    console.log("暂存结果", rv);
});
```

### 5.3 动态扩展

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addTooltip(msg, title)` | `string\|string[]`, `string?` | 在表单末尾追加注意事项；支持自定义标题，数组使用 `ul/li` 列表，自动适配表格列数和移动端布局 |
| `loadSubGrid(title, gridModel, loadedCallback)` | `string`, `DataGridModel`, `function?` | 在表单容器下方追加一个子表格（带标题），并触发加载回调 |
| `loadHtml(title, html)` | `string`, `string` | 在表单容器下方追加自定义 HTML；标题非空时使用 `widget-box` 包裹，标题放入 `widget-header`，内容放入 `widget-body`；无标题时直接追加内容块 |

#### `addTooltip(msg, title)` 参数详解

```js
$frm.addTooltip(msg, title);
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `msg` | `string\|string[]` | 是 | 单条提示文字或可信 HTML；数组中的每项显示为一个 `li`，保留传入顺序 |
| `title` | `string` | 否 | 提示标题，按纯文本展示；省略或传入空字符串时默认为“注意事项” |

返回当前 jQuery 集合，支持链式调用。需要多语标题时，由调用方传入已本地化的 `title`。

展示与插入规则：

1. 字符串显示为普通正文；数组使用 `ul.form-notice-list`，每条信息对应一个 `li`。字符串中的换行符不会自动转换为列表，多条说明请使用数组。
2. 忽略 `null`、`undefined` 和纯空白消息；过滤后没有内容时，不插入提示块。
3. 在每个 `.form-container` 的直属表格末尾追加一个提示行；提示单元格按表格实际列数设置 `colspan`，不再固定为 3 列，也不会向嵌套表格重复插入。存在多个 `tbody` 时，追加到最后一个。
4. `.form-container` 没有直属表格时，直接在容器末尾追加提示块；也支持对 `.form-container` 自身调用此方法。
5. 使用 `ace.css` 中的公共 `.form-notice.form-notice--guidance.form-notice--warning` 样式。移动端提示行全宽显示，正文自动换行，并保留左右留白和列表条目间距。
6. 重复调用会追加新的提示块，不会替换已有内容或自动去重。

示例：

```js
// 单条提示，使用默认标题“注意事项”
$frm.addTooltip("提交前请核对申请信息。");

// 多条提示，使用 ul/li 列表
$frm.addTooltip([
    "公章：贷款、签证等相关证明。",
    "人事章：非贷款、非签证用途的证明。",
    "包含法人章时，请用中、日双语填写用章事由。"
]);

// 自定义标题
$frm.addTooltip([
    "请填写完整的申请事由。",
    "请上传所需附件。"
], "填写须知");

// 兼容原有可信 HTML 正文
$frm.addTooltip("请先阅读<strong>办理要求</strong>，再提交申请。", "办理说明");
```

`msg` 正文按 HTML 插入，勿直接拼接未经处理的用户输入；`title` 使用文本方式写入，不解析 HTML。

#### `loadSubGrid` 参数详解

`gridModel` 为 `DataGridModel` 对象，完整字段说明参见 `docs/dataform-datagrid-model.md`，常用字段如下：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `ctrlId` | `string` | 表格控件唯一标识 |
| `table` | `string` | 数据表名 |
| `columns` | `string` | 需要显示的列，逗号分隔 |
| `gridStatus` | `"Add"\|"Edit"\|"View"` | 表格状态 |
| `rowEdit` | `boolean` | `true` 行内编辑，`false` 弹窗编辑 |
| `isSubGrid` | `boolean` | 是否作为子表处理（随主表保存时应为 `true`） |
| `operationButtons` | `number` | 工具栏按钮位运算组合，如 `285`=增删改查，`0`=无按钮 |
| `hasOperCol` | `boolean` | 是否显示操作列 |
| `defaultData` | `object` | 新增行默认值 |
| `requiredCols` | `string[]` | 必填列 |
| `editableCols` | `string[]` | 可编辑列 |
| `hiddenCols` | `string[]` | 隐藏列 |
| `filters` | `object\|null` | 过滤条件 |
| `showPager` | `boolean` | 是否显示分页 |
| `rows` | `number` | 每页行数 |
| `showSummaryFooter` | `boolean` | 是否显示底部汇总行 |
| `orderBy` | `string` | 排序表达式，如 `"ProductName asc"` |

示例：

```js
$frm.addTooltip("提交后不可撤回");
$frm.loadHtml("补充说明", "<p>请认真核对所有信息后再提交</p>");

$frm.loadSubGrid("合同明细", {
    ctrlId: "gridContractItems",
    table: "AppContractItem",
    columns: "ProductName,Spec,Qty,Price,TotalAmount",
    gridStatus: "Edit",
    rowEdit: true,
    isSubGrid: true,
    operationButtons: 285,
    hasOperCol: true,
    requiredCols: ["ProductName", "Qty"],
    editableCols: ["ProductName", "Spec", "Qty", "Price", "TotalAmount"],
    defaultData: { Qty: "1", Price: "0", TotalAmount: "0" },
    showSummaryFooter: true
}, function () {
    console.log("子表加载完成");
});
```

## 6. 控件注册（批量初始化）

这一组方法挂在表单对象上，由表单初始化脚本根据控件类型自动调用，执行时间早于 `formLoadedEvent`。通常不需要在 `onFormLoadedEvent` 中重复注册；动态追加控件后，可手动调用对应类型的初始化方法。

| 方法 | 说明 |
| --- | --- |
| `registerNumberEvent()` | 初始化 `.number-touchspin` 数字步进器（TouchSpin） |
| `registerTextareaEvent()` | 初始化 `textarea.limited` 字数限制提示（inputlimiter） |
| `registerReferenceEvent()` | 初始化参照控件事件：绑定弹窗点击、联动条件监听、参照搜索图标 |
| `registerFileEvent()` | 初始化附件控件：绑定上传弹窗和附件列表加载 |
| `registerMoneyEvent()` | 初始化 `.ctrl-money` 金额控件，自动挂载人民币大写联动 |
| `registerSliderEvent()` | 初始化 `.slider-input` 滑动范围控件（jRange） |
| `registerRatyEvent()` | 初始化 `.rating` 五星评分控件（Raty） |
| `registerTagEvent()` | 初始化 `.fap-tags` 标签输入控件并绑定校验联动 |
| `registerColorEvent()` | 初始化 `.colorpicker` 颜色选择控件 |
| `registerSelect2Event()` | 初始化 `.select2` 下拉控件并绑定校验联动 |
| `registerDatepickerEvent()` | 初始化 `.datetime-picker` 日期时间控件（含清空按钮、日历图标联动） |
| `registerLocalizationEvent()` | 初始化 `.multi-lang-input` 多语言输入控件 |
| `registerImageEvent()` | 初始化 `img[id^=avatar]` 图片上传控件 |
| `registerNativeEvent()` | 初始化 `input.native` 原生 HTML5 控件（如城市选择器） |
| `registerLatexEvent()` | 初始化 `div.latex` 数学公式编辑器（MathEditor） |
| `registerReadonlyLatexEvent()` | 初始化只读 LaTeX 展示控件，并支持点击复制 MathML |
| `registerIconEvent()` | 初始化 `.control-icon` 图标输入框，绑定 focus 时弹出图标选择器 |
| `registerAllControlInputChangeEvent()` | 统一监听表单内所有 `input/select/textarea` 的 `input change` 事件，归一触发 `formChangeEvent` |

说明：

- `registerReferenceEvent()` 还会处理参照控件的前置依赖条件（`data-refcondition`）联动清空逻辑。
- `registerAllControlInputChangeEvent()` 触发的 `formChangeEvent` 携带 `(name, type, value)` 三个参数，与 `onFormValueChangeEvent` 回调对应。

示例：

```js
// 通常由框架在表单加载后自动调用，无需手动调用全部方法
// 如需在动态添加控件后单独初始化：
$frm.registerSelect2Event();
$frm.registerDatepickerEvent();
```

## 7. 表单字段与局部控件操作

这一组方法也通常挂在表单对象上，用于统一读写某个字段。

### 7.1 字段读取与赋值

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `fieldCtrl(id)` | `string` | `jQuery` | 获取指定控件对象（`$(form).find("#id")`） |
| `getFieldValue(id)` | `string` | `string \| null` | 统一读取字段值，兼容普通控件、复选框组、富文本、单个复选框；控件不存在返回 `null` |
| `setFieldValue(id, value)` | `string`, `any` | 无 | 统一给字段赋值，自动触发 `change/blur`，兼容参照对象 |

说明：

1. 参照控件可传 `{ refId, refName }` 对象，方法会自动把 `refName` 写入 `XXXMC` 控件，把 `refId` 写入主控件。
2. `setFieldValue()` 对 `checkboxlist`、`richtextbox`、单个 `checkbox` 均有特殊处理。
3. `getFieldValue()` 单个 `checkbox` 勾选返回 `"1"`，未勾选返回 `"0"`。

示例：

```js
$frm.setFieldValue("UserName", "张三");
$frm.setFieldValue("DeptId", { refId: "D01", refName: "研发部" });

var deptId = $frm.getFieldValue("DeptId");
```

### 7.2 字段状态与样式

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `setFieldReadOnly(field, readonly)` | `string`, `boolean` | 设置只读状态 |
| `setFieldDisabled(field, disabled)` | `string`, `boolean` | 设置禁用状态 |
| `setControlStyle(field, style)` | `string`, `object` | 直接修改控件 CSS |
| `showControl(id)` | `string` | 显示控件及其布局单元格（委托给 `showCell()`） |
| `hideControl(id)` | `string` | 隐藏控件及其布局单元格（委托给 `hideCell()`） |

示例：

```js
$frm.setFieldReadOnly("Code", true);
$frm.setFieldDisabled("Status", true);
$frm.setControlStyle("Amount", { color: "red", fontWeight: "bold" });
$frm.hideControl("StopReason");
```

## 8. 表单生命周期事件

这一组方法用于给表单绑定业务逻辑事件。每次绑定前会先 `off` 同名事件，防止重复注册。

| 方法 | 回调参数 | 说明 |
| --- | --- | --- |
| `onFormLoadedEvent(cb)` | `(event, formStatus, isApproval, formData, subGridIds)` | 表单初始化且所有声明的子表首次成功加载后触发一次，详见下文 |
| `onFormValueChangeEvent(cb)` | `(event, fieldName, fieldType, value, isApproval)` | 表单任意控件值变化（由 `registerAllControlInputChangeEvent` 驱动）；`fieldName` 为 `name` 属性，`fieldType` 为控件类型，`value` 为新值 |
| `onFormBeforeValideEvent(cb)` | `(event, mainData)` | 保存前、正式校验前拦截；回调返回 `false` 终止流程 |
| `onFormBeforeSaveEvent(cb)` | `(event, entityData)` | 主表已校验通过、Ajax 保存前拦截；`entityData` 含 `mainData`、`subGridDataList`；返回 `false` 终止流程 |
| `onFormSubGridValidationFailedEvent(cb)` | `(event, entityData)` | `formSave()` 中 `saveSubGrid()` 返回 `false` 后触发一次；控件状态已恢复，`entityData` 为本次收集的数据；回调返回值不改变保存失败结果 |
| `onFormBeforeSubmitEvent(cb)` | `(event, billData)` | 提交单据前；`billData` 含 `formData` 及以子表名为 key 的子表数组 |
| `onApprovalEvent(cb)` | `(event, actionData)` | 审批动作事件（工作流场景） |

说明：

1. `onFormBeforeValideEvent` 的回调第二参数是 `mainData`（主表数据），不是完整的 `entityData`。
2. `onFormBeforeSaveEvent` 的回调第二参数是完整 `entityData`（含子表）。
3. 保存成功后框架会触发 `formAfterSaveEvent`，如需监听需直接用 jQuery `on("formAfterSaveEvent", cb)`。

### 8.1 `formLoadedEvent` 触发时机

通过 `Component/DataForm.cshtml` 加载主表及子表时，页面会等待以下两个条件同时满足：

1. 主表初始化脚本已经执行，控件注册及表单插件中的事件订阅已经完成。
2. 页面声明的所有子表均已完成首次成功加载，包括本地数据、空数据和异步返回的数据。

没有子表时，在主表初始化后触发。子表可能在页面开始监听前就已完成加载，框架通过表格的 `initialLoadComplete` 标记识别这种情况，不会漏掉通知。

每次页面加载只触发一次。子表后续翻页、排序、刷新不会再次触发。某个子表请求失败时，不会提前通知整体加载完成；该子表重试成功，且其他子表也已就绪后，才会触发。

等待范围是本次页面声明并存入 `$frm.data("subGridIds")` 的子表。之后通过 `loadSubGrid()` 动态追加的表格不会自动加入本次等待范围。单独渲染 `<data-form>` 的其他页面，也不会仅因订阅此事件而自动获得上述聚合通知。

应在表单插件初始化阶段订阅，例如 `FormEdit`、`FormView` 插件中的 `$frm.onFormLoadedEvent(...)`。事件不缓存、不补发，在整体加载完成后才添加监听，不会收到此前的通知。

### 8.2 加载完成回调参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `event` | jQuery 事件对象 | `event.target` 为当前表单 DOM 元素 |
| `formStatus` | `string` | `"add"`、`"edit"` 或 `"view"`，来自 `$frm.data("formStatus")` |
| `isApproval` | `boolean` | 由订阅方法根据表单 ID 是否为 `frm-bill-approval` 计算 |
| `formData` | `object` | 来自 `$frm.data("formData")`，为表单初始化时保存的数据，不是实时收集的当前编辑值 |
| `subGridIds` | `string[]` | 子表 DOM ID 数组，例如 `["grid-details", "grid-payments"]`；无子表时为 `[]` |

原生 `formLoadedEvent` 的参数为 `(event, formStatus, formData, subGridIds)`；`onFormLoadedEvent` 会在回调第三个位置插入 `isApproval`，已有只接收前两个或前三个参数的回调可以继续使用。

`onFormLoadedEvent` 每次调用都会先移除同名事件监听，再绑定新回调；不要多次调用它来追加多个处理器，可在同一个回调中组织多个初始化操作。

### 8.3 使用示例

```js
$frm.onFormLoadedEvent(function (event, formStatus, isApproval, formData, subGridIds) {
    // 主表控件已初始化，声明的子表也已完成首次数据加载。
    if (formStatus === "add") {
        $frm.fieldCtrl("Code").focus();
    }

    console.log("表单初始数据", formData);
    console.log("是否审批表单", isApproval);
    const gridIds = subGridIds || [];
    gridIds.forEach(function (gridId) {
        const $grid = $frm.subGrid(gridId);
        console.log(gridId, $grid.jqGrid("getRowData"));
    });
});

$frm.onFormBeforeSaveEvent(function (event, entityData) {
    if (!entityData.mainData.DeptId) {
        $frm.fieldCtrl("DeptId").showErrorMsg("部门不能为空");
        return false;
    }
});
```

### 8.3 子表保存校验失败通知

在表单插件初始化阶段注册：

```js
$frm.onFormSubGridValidationFailedEvent(function (event, entityData) {
    $.warningMsg("子表校验未通过，请检查后重新保存");
});
```

当 `formSave()` 调用 `saveSubGrid()` 返回 `false` 时，先恢复控件原有的 `disabled/readonly` 状态，再触发 `formSubGridValidationFailedEvent`。每次保存失败只通知一次，不会按失败行数重复通知；随后 `formSave()` 返回 `false`，不再执行主表保存请求。回调返回值不改变此结果。

回调参数：

| 参数 | 说明 |
| --- | --- |
| `event` | jQuery 事件对象，`event.target` 为当前表单 DOM 元素 |
| `entityData` | 本次保存前收集的数据，含 `mainData`、`subGridDataList`；不包含失败子表或失败行清单 |

部分子表行可能已保存成功，此事件不表示已保存的数据会回滚。直接调用 `saveSubGrid()`、主表校验失败或其他保存阶段中断时，不触发此事件。

注册方法支持链式调用；重复注册会先移除同名监听，再绑定新回调。多个处理逻辑应组织在同一个回调中。`JavascriptTemplate.tt` 的表单编辑模板已提供该事件的注册骨架及说明。

## 9. 单控件 UI 与交互增强

这一组通常直接挂在单个输入控件上。

### 9.1 布局显隐与错误态

| 方法 | 说明 |
| --- | --- |
| `showCell()` | 显示当前控件及其布局单元格（PC 端同时显示左侧 Label `td`，移动端显示 `.form-group`） |
| `hideCell()` | 隐藏当前控件及其布局单元格（含左侧 Label） |
| `showErrorMsg(msg)` | 手动标红并显示错误信息，同时调用全局 `$.warningMsg` 气泡 |
| `removeErrorMsg()` | 清理错误信息和红框（移除 `.has-error` 和 `.error` 元素） |

示例：

```js
$frm.fieldCtrl("Amount").showErrorMsg("金额不正确");
$frm.fieldCtrl("Amount").removeErrorMsg();

// 配合校验规则动态控制显隐
if (showField) {
    $frm.fieldCtrl("Reason").showCell().addRequiredRule("原因必填");
} else {
    $frm.fieldCtrl("Reason").removeValidationRule().hideCell();
}
```

### 9.2 事件绑定与交互增强

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `onInputChange(cb)` | `function(el, value)` | 绑定 `input + change`，适合实时联动（用户每次按键均触发） |
| `onChange(cb)` | `function(el, value)` | 只绑定 `change`，适合失焦后处理 |
| `chineseDigit()` | 无 | 把金额转成人民币大写并追加显示在控件旁（依赖全局 `$.chineseDigit`） |
| `numberSettings(opts)` | `object` | 动态更新 TouchSpin 数字步进器配置（通过触发 `touchspin.updatesettings` 事件） |

示例：

```js
$frm.fieldCtrl("Amount").onInputChange(function (el, value) {
    console.log(value);
}).chineseDigit();

$frm.fieldCtrl("Qty").numberSettings({
    min: 0,
    max: 999,
    step: 1
});
```

## 10. 子表页签与复合表单联控

### 10.1 子表/页签本身的方法

这一组通常挂在子表 Grid 对象上。

| 方法 | 说明 |
| --- | --- |
| `hideGrid()` | 隐藏当前子表和对应页签，标记 `discard=true`；若隐藏的是当前激活页签则自动切换到第一个可见页签 |
| `showGrid()` | 显示当前子表和对应页签，标记 `discard=false`；若无激活页签则自动激活当前页签 |

说明：

- Grid 的 DOM ID 规则为 `grid_XXX`（前缀 5 字符），方法内部通过 `id.substring(5)` 提取核心 ID。
- 同时兼容 `widget-box` 布局（无 Tab 的独立子表容器）。

示例：

```js
var $subGrid = $frm.subGrid("grid-details");
$subGrid.hideGrid();
$subGrid.showGrid();
```

### 10.2 主表单对子表的联控方法

这一组通常挂在主表单对象上。

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `subGrid(id)` | `jQuery` | 按 ID 直接返回子表对象（`$("#id")`） |
| `addSubGrid(id)` | `jQuery` | 将子表 DOM ID 追加到当前表单的 `subGridIds` 数组；重复 ID 自动忽略，支持链式调用 |
| `getSubTableGrid(gridId)` | `jQuery` | `subGrid()` 的语义化别名 |
| `hideSubGrid(gid)` | 无 | 隐藏指定子表（委托给 `hideGrid()`） |
| `showSubGrid(gid)` | 无 | 显示指定子表（委托给 `showGrid()`） |
| `saveSubGrid()` | `boolean` | 保存所有子表中正在编辑的行；任意一行校验失败即返回 `false` |
| `getChildGridData()` | `array \| false \| null` | 获取所有需要提交的子表数据，忽略 `discard=true` 的子表；行校验失败返回 `false`；无子表返回 `null` |
| `collectionSubGridDatas()` | `array \| false \| null` | 仅收集 `editurl=clientArray` 且 `datatype=local` 的子表数据（随主表单一次性批量保存） |

说明：

- 表单的 `$frm.data("subGridIds")` 保存子表 ID 数组，无子表时为 `[]`（初始 HTML 的 `data-sub-grid-ids` 属性也必须使用 JSON 数组格式），`saveSubGrid/getChildGridData/collectionSubGridDatas` 均依赖该数据。`Component/DataForm.cshtml` 通过 jQuery `.data()` 写入，读取时不要假定 DOM 属性也会同步更新。
- `addSubGrid(id)` 仅登记已存在的子表，不负责渲染或加载；不会改变本次 `formLoadedEvent` 的初始等待范围。参数使用完整 DOM ID，例如 `grid-details`。
- `id` 为单个字符串，方法会去掉首尾空白；非字符串、空字符串和纯空白参数会被忽略。登记时按完整 ID 去重，原有子表顺序保持不变，新 ID 追加到数组末尾；尚未设置 `subGridIds` 时自动创建数组。

> **登记后参与保存与数据收集：** 通过 `addSubGrid(id)` 登记的子表，会参与后续 **`saveSubGrid()`、`getChildGridData()` 和 `collectionSubGridDatas()`** 的处理，**各方法原有的校验及筛选规则仍然生效**。
>
> **支持链式登记：** 方法返回当前 jQuery 表单集合，可以连续调用以登记多个子表，例如 `$frm.addSubGrid("grid-details").addSubGrid("grid-payments")`。

示例：

```js
// 在子表创建完成后登记完整 DOM ID。
$frm.addSubGrid("grid-details").addSubGrid("grid-payments");
$frm.addSubGrid("grid-details"); // 重复登记会被忽略。

console.log($frm.data("subGridIds"));
// 原先无子表时，结果为 ["grid-details", "grid-payments"]。

$frm.hideSubGrid("grid-details");
$frm.showSubGrid("grid-details");

if ($frm.saveSubGrid() === false) {
    return;
}

var childDatas = $frm.getChildGridData();
```

## 11. 高级组件与弹窗能力

这一组主要是 `dataForm.js` 里较复杂的 UI 能力。

### 11.1 自动完成与参照选择

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `typeahead(tn, cn, filters)` | `string`, `string`, `object?` | 自动完成联想输入框，基于 Bootstrap Typeahead，向 `/basis/api/core/typeahead` 发请求 |
| `showInlineReferenceDialog($grid)` | `jQuery` | jqGrid 行内编辑专用参照弹窗，支持前置依赖校验、多列 Mapping 回填 |
| `showFormReferenceDialog()` | 无 | 普通表单版参照弹窗，操作 `Id + IdMC` 双 Input 结构 |
| `showReferenceDialog(checkCb, okCb, clearCb)` | `function`, `function`, `function` | 参照弹窗核心构建器，底层实现，支持树形/网格/多选 Tag |

说明：

1. `showInlineReferenceDialog()` 适合 jqGrid 行内编辑列；`showFormReferenceDialog()` 适合普通表单。
2. `showReferenceDialog()` 是更底层的通用实现，前两者内部均调用它。
3. 多选参照在弹窗打开时会自动回显已选 Tag，并绑定全选/单选联动事件。
4. 参照配置通过控件的 `data-*` 属性（`reftype`、`fid`、`refid`、`refname`、`multi`、`mapping`、`refcondition` 等）传入。

### 11.2 附件、富文本、图片与其它富组件

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `showFileDialog(successCb)` | `function?` | 附件分片上传/断点续传对话框（bootstrap-fileinput），支持文件格式、大小、数量限制；上传或删除成功后触发回调 |
| `initRichtextbox()` | 无 | 初始化 TinyMCE 富文本，集成图片压缩上传、CSRF Token、全屏 Modal 修复 |
| `showEmployeeDialog(ismulti)` | `boolean` | 人员选择器对话框；单选模式自动追加清空按钮，多选模式写入 Tag 组件 |
| `loadFormFileList()` | 无 | 加载表单下方附件列表（GET `/Basis/Annex/List/{fid}`） |
| `loadFormLatexInput()` | 无 | 加载 MathEditor LaTeX 编辑器并双向绑定至隐藏 Input |
| `loadFormRatingInput()` | 无 | 加载 jQuery Raty 五星评分组件 |
| `loadFormImageInput()` | 无 | 加载独立图片上传控件并联动 jQuery Validate |
| `loadMultilangInput(opts)` | `object` | 加载多语言输入组件；`opts` 含 `languages`、`placeholders`、`language` |
| `showIconDialog()` | 无 | 弹出 FontAwesome 图标选择器（控件未禁用时才弹出） |
| `initImageControl(cb)` | `function(url)` | 基于 x-editable 的行内图片上传裁剪控件，上传成功后回调图片 URL |

示例：

```js
$("#Intro").initRichtextbox();
$("#EmployeeName").showEmployeeDialog(false);
$("#AnnexButton").showFileDialog(function () {
    console.log("附件变更完成");
});
$("#Icon").showIconDialog();
```

## 12. 全局事件委托

`dataForm.js` 通过 `$(document).on(...)` 注册了以下全局委托事件，无需手动绑定，页面加载后自动生效。

| 选择器 | 事件 | 说明 |
| --- | --- | --- |
| `.employee-selector > input` | `click` | 点击人员输入框时弹出单选人员选择器 |
| `.employee-selector > .input-group-addon` | `click` | 点击人员输入框旁的按钮时，委托触发输入框 click |
| `.fap-refrence` | `change` | 参照 ID 隐藏域变化时，根据值是否为空动态追加/移除"清空（×）"按钮和"详情（眼睛）"按钮 |
| `.refrence-view` | `click` | 点击参照详情图标时，弹出 `ReferenceInfo` 详情对话框 |
| `.form-control.common-input, .form-control.control-icon` | `input change` | 输入框值变化时自动追加清空按钮，并在输入框右侧实时预览图标 |
| `.input-clear` | `click` | 清空按钮：清空相邻输入框的值，并级联清空 `data-mapping` 映射的所有关联字段；若兄弟元素被禁用则不执行 |
| `.attached-file-oper` | `click` | 附件操作按钮：`oper=2` 弹出编辑对话框，`oper=3` 确认删除，`oper=5` 打开 PDF 水印页 |

说明：

- `.input-clear` 点击时会自动处理颜色选择器重置、`checkboxlist` 取消勾选、`checkbox` 取消勾选等各类控件的清空逻辑。

## 13. 常见组合用法

### 13.1 表单保存前做业务拦截

```js
var $frm = $("#frm-user");

$frm.onFormBeforeSaveEvent(function (event, entityData) {
    if (!entityData.mainData.DeptId) {
        $frm.fieldCtrl("DeptId").showErrorMsg("部门不能为空");
        return false;
    }
});

$frm.formSave();
```

### 13.2 动态控制字段必填与显隐

```js
var $stopReason = $frm.fieldCtrl("StopReason");

if ($frm.getFieldValue("Status") === "Stop") {
    $stopReason.showCell().addRequiredRule("停用原因必须填写");
} else {
    $stopReason.removeValidationRule().hideCell();
}
```

### 13.3 表单与子表一起提交

```js
if ($frm.validateForm() === false) {
    return;
}

if ($frm.saveSubGrid() === false) {
    return;
}

var entityData = $frm.collectionFromData();
console.log(entityData);
```

### 13.4 普通参照回填

```js
$frm.fieldCtrl("DeptIdMC").showFormReferenceDialog();
```

### 13.5 检测离开前是否有未保存的脏数据

```js
window.onbeforeunload = function () {
    if ($frm.formDataHasChanged()) {
        return "有未保存的修改，确定离开？";
    }
};
```

### 13.6 监听任意字段变化做联动

```js
// registerAllControlInputChangeEvent 注册后，统一在此处理所有联动
$frm.onFormValueChangeEvent(function (event, fieldName, fieldType, value) {
    if (fieldName === "TypeCode") {
        $frm.hideControl("SubType");
        $frm.fieldCtrl("SubType").removeValidationRule();
        if (value === "A") {
            $frm.showControl("SubType");
            $frm.fieldCtrl("SubType").addRequiredRule("子类型必填");
        }
    }
});
```

## 14. 使用建议

1. 普通字段读写优先走 `fieldCtrl / getFieldValue / setFieldValue`，不要到处直接 `find("#xxx").val(...)`。
2. 动态校验优先走 `addRequiredRule`、`addGtRule` 这类包装方法，既会加规则，也会处理必填红星等 UI。
3. 表单保存优先走 `formSave()`，不要绕过它直接手写 `/saveform` Ajax，否则容易漏掉子表保存、事件拦截和脏数据判断。
4. 子表显示控制优先走 `hideSubGrid / showSubGrid`，不要只隐藏 DOM，否则 `discard` 标记不会同步。
5. 参照、附件、富文本、图片这些复杂控件优先复用 `dataForm.js` 现成方法，不建议页面里重复封装第二套逻辑。
6. 隐藏控件时记得调用 `removeValidationRule()` 清除对应的校验规则，否则表单将因隐藏字段的必填规则而无法提交。
7. 控件注册方法（`registerXxxEvent`）通常由框架在表单加载后统一调用，只有在动态往表单中追加新控件后才需要手动调用对应的注册方法。

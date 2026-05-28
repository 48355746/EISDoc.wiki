# `dataForm.js` 接口文档

## 1. 说明

本文根据以下源码整理：

- `samples/Eis.WebHost/wwwroot/Scripts/Controls/dataForm.js`

整理范围包含：

1. `jquery.validate` 自定义校验器
2. 动态表单校验规则扩展方法
3. 表单整体操作方法
4. 字段/控件操作方法
5. 子表与复合表单联控方法
6. 参照、附件、富文本、图片等复杂组件方法

本文主要总结 `dataForm.js` 里对外可直接调用的接口，按“用途相近”分组，而不是按源码先后顺序展开。

## 2. 分类总览

按用途看，`dataForm.js` 的接口大致分成 8 组：

1. `jquery.validate` 自定义校验器
2. 动态校验规则扩展
3. 表单整体操作
4. 表单字段与局部控件操作
5. 表单生命周期事件
6. 单控件 UI 与交互增强
7. 子表页签与复合表单联控
8. 高级组件与弹窗能力

## 3. `jquery.validate` 自定义校验器

这一组不是 `$.fn` 方法，而是通过 `$.validator.addMethod(...)` 注册到 `jquery.validate` 里的规则名。

### 3.1 字节长度与命名格式

| 规则名 | 说明 |
| --- | --- |
| `chineseByteLength` | 按中英文混合字节长度校验 |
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
```

### 3.2 日期比较规则

| 规则名 | 说明 |
| --- | --- |
| `gtdate` | 当前日期必须大于目标日期 |
| `gedate` | 当前日期必须大于等于目标日期 |
| `ltdate` | 当前日期必须小于目标日期 |
| `ledate` | 当前日期必须小于等于目标日期 |

### 3.3 数值比较规则

| 规则名 | 说明 |
| --- | --- |
| `gt` | 当前值必须大于目标值 |
| `ge` | 当前值必须大于等于目标值 |
| `lt` | 当前值必须小于目标值 |
| `le` | 当前值必须小于等于目标值 |
| `eq` | 当前值必须等于目标值 |

### 3.4 业务格式规则

| 规则名 | 说明 |
| --- | --- |
| `checkAnnex` | 校验指定业务批次号是否已上传附件 |
| `phoneCN` | 手机号校验 |
| `identityCard` | 身份证号校验 |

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
| `addEqualToRule(targetId, message)` | `string`, `string` | 添加与目标控件全等校验 |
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
| `addEqRule(targetId, message)` | `string\|number`, `string` | 当前值必须等于目标值 |

### 4.4 必填与附件规则

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addFileRequiredRule(uid, message)` | `string`, `string` | 给附件控件添加必传校验，并补必填红星 |
| `addRequiredRule(message)` | `string` | 通用必填规则；附件控件会自动走附件必填逻辑 |
| `removeValidationRule(ruleName)` | `string?` | 移除指定规则或全部规则，并清理红星/错误态 |

示例：

```js
$frm.fieldCtrl("EndDate").addRequiredRule("结束日期不能为空");
$frm.fieldCtrl("Amount").addGtRule(0, "金额必须大于0");
$frm.fieldCtrl("Annex").addFileRequiredRule($frm.fieldCtrl("Annex").val(), "请上传附件");
```

## 5. 表单整体操作

这一组方法通常挂在表单对象上，例如：

```js
var $frm = $("#frm-user");
```

### 5.1 校验与数据收集

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `validateForm()` | `boolean` | 校验整张表单，临时解禁 `disabled/readonly` 控件参与校验 |
| `collectionFromData()` | `object \| false` | 收集完整提交对象，包含主表、子表和防伪令牌 |
| `getFormData()` | `object` | 只收集主表发生变化的数据 |
| `formDataHasChanged()` | `boolean` | 根据 DOM 默认值判断整张表单是否有脏数据 |

说明：

1. `getFormData()` 对富文本、复选框组、多选参照、数字步进器做了特殊处理。
2. `collectionFromData()` 内部会继续调用子表数据收集。

### 5.2 保存与暂存

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `formSave(allowTip = true)` | `boolean` | `object \| false` | 完整保存流程，包含校验、拦截、脏数据判断、子表保存、Ajax 保存 |
| `temporarySave(afterSaveCallback)` | `function?` | `boolean` | 暂存表单，绕过严格必填流程，适合草稿箱 |

说明：

1. `formSave()` 内部会依次触发 `formBeforeValideEvent`、`formBeforeSaveEvent`。
2. 保存成功后源码会触发 `formAfterSaveEvent`，但当前文件没有提供对应的 `onFormAfterSaveEvent()` 快捷绑定器。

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

## 6. 表单字段与局部控件操作

这一组方法也通常挂在表单对象上，用于统一读写某个字段。

### 6.1 字段读取与赋值

| 方法 | 参数 | 返回值 | 说明 |
| --- | --- | --- | --- |
| `fieldCtrl(id)` | `string` | `jQuery` | 获取指定控件对象 |
| `getFieldValue(id)` | `string` | `string \| null` | 统一读取字段值，兼容普通控件、复选框组、富文本、单个复选框 |
| `setFieldValue(id, value)` | `string`, `any` | 无 | 统一给字段赋值，兼容普通值和参照对象 |

说明：

1. 参照控件可传 `{ refId, refName }`。
2. `setFieldValue()` 会主动触发 `change`，普通控件还会触发 `blur`。

示例：

```js
$frm.setFieldValue("UserName", "张三");
$frm.setFieldValue("DeptId", { refId: "D01", refName: "研发部" });

var deptId = $frm.getFieldValue("DeptId");
```

### 6.2 字段状态与样式

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `setFieldReadOnly(field, readonly)` | `string`, `boolean` | 设置只读状态 |
| `setFieldDisabled(field, disabled)` | `string`, `boolean` | 设置禁用状态 |
| `setControlStyle(field, style)` | `string`, `object` | 直接修改控件 CSS |
| `showControl(id)` | `string` | 显示控件及其布局单元格 |
| `hideControl(id)` | `string` | 隐藏控件及其布局单元格 |
| `addTooltip(msg)` | `string` | 在表单末尾追加说明或提示块 |

示例：

```js
$frm.setFieldReadOnly("Code", true);
$frm.setFieldDisabled("Status", true);
$frm.setControlStyle("Amount", { color: "red", fontWeight: "bold" });
$frm.hideControl("StopReason");
$frm.addTooltip("<span class='text-warning'>提交后不可撤回</span>");
```

## 7. 表单生命周期事件

这一组方法用于给表单绑定业务逻辑事件。

| 方法 | 回调参数 | 说明 |
| --- | --- | --- |
| `onFormLoadedEvent(cb)` | `(event, formStatus, isApproval)` | 表单加载完成 |
| `onFormValueChangeEvent(cb)` | `(event, fieldId, text, value, isApproval)` | 字段值变化 |
| `onFormBeforeValideEvent(cb)` | `(event, entityData)` | 保存前、正式校验前拦截 |
| `onFormBeforeSaveEvent(cb)` | `(event, entityData)` | 主表已校验通过、Ajax 保存前拦截 |
| `onFormBeforeSubmitEvent(cb)` | `(event, billData)` | 提交单据前，把主表和子表整理成 `billData` |
| `onApprovalEvent(cb)` | `(event, actionData)` | 审批动作事件 |

示例：

```js
$frm.onFormLoadedEvent(function (event, formStatus) {
    if (formStatus === "add") {
        $frm.fieldCtrl("Code").focus();
    }
});

$frm.onFormBeforeSaveEvent(function (event, entityData) {
    if (!entityData.mainData.UserName) {
        $.warningMsg("用户名不能为空");
        return false;
    }
});
```

## 8. 单控件 UI 与交互增强

这一组通常直接挂在单个输入控件上。

### 8.1 布局显隐与错误态

| 方法 | 说明 |
| --- | --- |
| `showCell()` | 显示当前控件及其布局单元格 |
| `hideCell()` | 隐藏当前控件及其布局单元格 |
| `showErrorMsg(msg)` | 手动标红并显示错误信息 |
| `removeErrorMsg()` | 清理错误信息和红框 |

示例：

```js
$frm.fieldCtrl("Amount").showErrorMsg("金额不正确");
$frm.fieldCtrl("Amount").removeErrorMsg();
```

### 8.2 事件绑定与交互增强

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `onInputChange(cb)` | `function` | 绑定 `input + change`，适合实时联动 |
| `onChange(cb)` | `function` | 只绑定 `change`，适合失焦后处理 |
| `chineseDigit()` | 无 | 把金额转成人民币大写并显示在旁边 |
| `numberSettings(opts)` | `object` | 动态更新 TouchSpin 数字步进器配置 |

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

## 9. 子表页签与复合表单联控

### 9.1 子表/页签本身的方法

这一组通常挂在子表 Grid 对象上。

| 方法 | 说明 |
| --- | --- |
| `hideGrid()` | 隐藏当前子表和对应页签，并标记 `discard=true` |
| `showGrid()` | 显示当前子表和对应页签，并标记 `discard=false` |

示例：

```js
var $subGrid = $frm.subGrid("grid-details");
$subGrid.hideGrid();
$subGrid.showGrid();
```

### 9.2 主表单对子表的联控方法

这一组通常挂在主表单对象上。

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `subGrid(id)` | `jQuery` | 按基础 ID 获取子表对象，兼容特殊 Tab 场景 |
| `getSubTableGrid(gridId)` | `jQuery` | `subGrid()` 的语义化别名 |
| `hideSubGrid(gid)` | 无 | 隐藏指定子表 |
| `showSubGrid(gid)` | 无 | 显示指定子表 |
| `saveSubGrid()` | `boolean` | 保存所有子表中正在编辑的行 |
| `getChildGridData()` | `array \| false \| null` | 获取所有需要提交的子表数据，忽略 `discard=true` 的子表 |
| `collectionSubGridDatas()` | `array \| false \| null` | 仅收集 `clientArray + local` 的子表数据 |

示例：

```js
$frm.hideSubGrid("grid-details");
$frm.showSubGrid("grid-details");

if ($frm.saveSubGrid() === false) {
    return;
}

var childDatas = $frm.getChildGridData();
```

## 10. 高级组件与弹窗能力

这一组主要是 `dataForm.js` 里较复杂的 UI 能力。

### 10.1 自动完成与参照选择

| 方法 | 说明 |
| --- | --- |
| `typeahead(tn, cn, filters)` | 自动完成输入 |
| `showInlineReferenceDialog($grid)` | Grid 行内编辑版参照弹窗 |
| `showFormReferenceDialog()` | 普通表单版参照弹窗 |
| `showReferenceDialog(checkCb, okCb, clearCb)` | 参照弹窗核心构建器 |

说明：

1. `showInlineReferenceDialog()` 适合 jqGrid 行内编辑列。
2. `showFormReferenceDialog()` 适合普通表单中的 `Id + MC` 参照结构。
3. `showReferenceDialog()` 是更底层的通用实现，通常在前两者内部调用。

### 10.2 附件、富文本、图片与其它富组件

| 方法 | 说明 |
| --- | --- |
| `showFileDialog(successCb)` | 附件上传/删除对话框 |
| `initRichtextbox()` | 初始化 TinyMCE 富文本 |
| `showEmployeeDialog(ismulti)` | 人员选择器 |
| `loadFormFileList()` | 加载表单下方附件列表 |
| `loadFormLatexInput()` | 加载 Latex 编辑器 |
| `loadFormRatingInput()` | 加载评分组件 |
| `loadFormImageInput()` | 加载图片上传控件 |
| `loadMultilangInput(opts)` | 加载多语言输入控件 |
| `showIconDialog()` | 弹出图标选择器 |
| `initImageControl(cb)` | 初始化图片上传/裁剪控件 |

示例：

```js
$("#Intro").initRichtextbox();
$("#EmployeeName").showEmployeeDialog(false);
$("#AnnexButton").showFileDialog(function () {
    console.log("附件变更完成");
});
$("#Icon").showIconDialog();
```

## 11. 常见组合用法

### 11.1 表单保存前做业务拦截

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

### 11.2 动态控制字段必填与显隐

```js
var $stopReason = $frm.fieldCtrl("StopReason");

if ($frm.getFieldValue("Status") === "Stop") {
    $stopReason.showCell().addRequiredRule("停用原因必须填写");
} else {
    $stopReason.removeValidationRule().hideCell();
}
```

### 11.3 表单与子表一起提交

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

### 11.4 普通参照回填

```js
$frm.fieldCtrl("DeptIdMC").showFormReferenceDialog();
```

## 12. 使用建议

1. 普通字段读写优先走 `fieldCtrl / getFieldValue / setFieldValue`，不要到处直接 `find("#xxx").val(...)`。
2. 动态校验优先走 `addRequiredRule`、`addGtRule` 这类包装方法，既会加规则，也会处理必填红星等 UI。
3. 表单保存优先走 `formSave()`，不要绕过它直接手写 `/saveform` Ajax，否则容易漏掉子表保存、事件拦截和脏数据判断。
4. 子表显示控制优先走 `hideSubGrid / showSubGrid`，不要只隐藏 DOM，否则 `discard` 标记不会同步。
5. 参照、附件、富文本、图片这些复杂控件优先复用 `dataForm.js` 现成方法，不建议页面里重复封装第二套逻辑。

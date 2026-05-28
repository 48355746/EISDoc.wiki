# Dynamic Validation Rules Extension

## 1. 说明

这份文档只总结“动态表单验证规则扩展模块”本身的方法，不展开 `validateForm()`、`formSave()`、子表保存等其他表单能力。


模块特点：

1. 基于 `jquery.validate.js`。
2. 用于运行时动态添加、移除校验规则。
3. 方法支持链式调用。

## 2. 常见调用方式

接口定义推荐写法：

```js
$frm.fieldCtrl("Age").addGtRule(18, "年龄必须大于18");
```

项目里常见写法：

```js
$frm.find("#Age").addGtRule(18, "年龄必须大于18");
```

两种写法本质上都是对某个控件追加校验。

## 3. 方法总览

### 3.1 数值比较

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addGtRule(valueOrSelector, message)` | `number|string`, `string` | 当前值必须大于目标值 |
| `addGeRule(valueOrSelector, message)` | `number|string`, `string` | 当前值必须大于等于目标值 |
| `addLtRule(valueOrSelector, message)` | `number|string`, `string` | 当前值必须小于目标值 |
| `addLeRule(valueOrSelector, message)` | `number|string`, `string` | 当前值必须小于等于目标值 |
| `addEqRule(valueOrSelector, message)` | `number|string`, `string` | 当前值必须等于目标值 |

说明：

1. `valueOrSelector` 可以传固定值，如 `0`、`100`。
2. 也可以传另一个控件选择器，如 `"#MinValue"`。

示例：

```js
$frm.find("#RefundAmount").addGtRule(0, "退货金额必须大于0！");

$frm.find("#LifeMonth").addGeRule("#DprnNum", "资产寿命必须大于等于累计折旧次数！");

$frm.find("#MaxValue").addGtRule("#MinValue", "最大值要大于最小值");

$frm.find("#Score").addEqRule(100, "分数必须等于100");
```

### 3.2 日期比较

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addGtDateRule(valueOrSelector, message)` | `string`, `string` | 当前日期必须大于目标日期 |
| `addGeDateRule(valueOrSelector, message)` | `string`, `string` | 当前日期必须大于等于目标日期 |
| `addLtDateRule(valueOrSelector, message)` | `string`, `string` | 当前日期必须小于目标日期 |
| `addLeDateRule(valueOrSelector, message)` | `string`, `string` | 当前日期必须小于等于目标日期 |

说明：

1. 参数既可以是固定日期字符串，如 `"2026-01-01"`。
2. 也可以是另一个日期控件选择器，如 `"#StartDate"`。

示例：

```js
$frm.find("#EndDate").addGeDateRule("#StartDate", "结束日期必须大于等于开始日期！");

$frm.find("#PlanDate").addLeDateRule("2026-12-31", "日期必须在2026年内");
```

### 3.3 必填、等值、格式

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addRequiredRule(message)` | `string` | 添加必填校验 |
| `addEqualToRule(controlId, message)` | `string`, `string` | 当前值必须等于另一个控件的值 |
| `addPinYinRule()` | 无 | 添加拼音格式校验 |
| `addDbNameRule()` | 无 | 添加数据库命名规则校验 |

说明：

1. `addEqualToRule` 常用于确认密码、金额同步、两字段一致校验。
2. `addPinYinRule` 常用于编码、拼音缩写字段。
3. `addDbNameRule` 常用于表名、字段名这类数据库对象命名校验。

示例：

```js
$frm.find("#ContEndDate").addRequiredRule("实际合同结束日期需要填写");

$frm.find("#ConfirmPassword").addEqualToRule("Password", "两次密码输入不一致");

$frm.find("#Code").addPinYinRule();

$frm.find("#TableName").addDbNameRule();
$frm.find("#ColName").addDbNameRule();
```

### 3.4 附件必传

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `addFileRequiredRule(fileValue, message)` | `string`, `string` | 当前附件控件必须已上传文件 |

说明：

1. 常用于“附件必须上传”的场景。
2. 一般传当前附件控件的值，如 `$annex.val()`。

示例：

```js
$frm.find("#AcceptanceAttachment")
    .addFileRequiredRule($frm.find("#AcceptanceAttachment").val(), "验收单附件不能为空！");

$frm.find("#Attachment")
    .addFileRequiredRule($frm.find("#Attachment").val(), "子女出生证明必须上传！");
```

### 3.5 移除校验

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `removeValidationRule([ruleName])` | 可选 `string` | 移除当前控件的校验规则 |

说明：

1. 业务脚本里最常见的是无参调用，直接移除当前控件校验。
2. 接口定义里也有按规则名移除的描述，实际以当前运行脚本为准。

示例：

```js
$frm.find("#StopReason").removeValidationRule();
$frm.find("#Remark").removeValidationRule();
$frm.find("#AcceptanceAttachment").removeValidationRule();
```

### 3.6 控件错误提示

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `showErrorMsg(message)` | `string` | 在当前控件上显示错误消息 |
| `removeErrorMsg()` | 无 | 清除当前控件错误消息 |

说明：

1. 这两个方法更适合复杂业务校验，不一定依赖 `rules("add")`。
2. 常用于保存前、自定义校验、唯一性校验。

示例：

```js
if (isExists) {
    $frm.find("#SupplierName").showErrorMsg("该供应商名称已存在，请重新输入！");
} else {
    $frm.find("#SupplierName").removeErrorMsg();
}

if (sameLocation) {
    $frm.find("#TransLocation").showErrorMsg("新库存地点不能与原库存地点相同！");
}
```

## 4. 项目里确认过的实际方法

根据当前项目脚本用例，可以确认以下方法已被实际使用：

- `addRequiredRule`
- `addGtRule`
- `addGeRule`
- `addGeDateRule`
- `addEqRule`
- `addDbNameRule`
- `addFileRequiredRule`
- `addPinYinRule`
- `removeValidationRule`
- `showErrorMsg`
- `removeErrorMsg`

另外，接口定义中还声明了这些同类方法：

- `addLtRule`
- `addLeRule`
- `addGtDateRule`
- `addLtDateRule`
- `addLeDateRule`
- `addEqualToRule`

## 5. 推荐写法

### 5.1 单个控件直接加规则

```js
$frm.find("#InvoicePrice").addGtRule(0, "单价必须大于0！");
```

### 5.2 两字段联动校验

```js
$frm.find("#MaxValue").addGtRule("#MinValue", "最大值要大于最小值");
```

### 5.3 日期前后关系校验

```js
$frm.find("#EndDate").addGeDateRule("#StartDate", "结束日期必须大于等于开始日期！");
```

### 5.4 条件切换时动态增删规则

```js
if ($frm.find("#IsAcceptance").prop("checked")) {
    $frm.find("#AcceptanceAttachment")
        .addFileRequiredRule($frm.find("#AcceptanceAttachment").val(), "验收单附件不能为空！");
} else {
    $frm.find("#AcceptanceAttachment").removeValidationRule();
}
```

### 5.5 自定义业务校验错误提示

```js
if ($frm.find("#Location").val() === $frm.find("#TransLocation").val()) {
    $frm.find("#TransLocation").showErrorMsg("新库存地点不能与原库存地点相同！");
    return false;
}

$frm.find("#TransLocation").removeErrorMsg();
```

## 6. 一句总结

如果只记一个使用心智模型，可以这样理解：

1. `addXxxRule(...)`：给控件动态追加校验。
2. `removeValidationRule()`：把当前控件校验拿掉。
3. `showErrorMsg(...)` / `removeErrorMsg()`：处理规则之外的业务错误提示。


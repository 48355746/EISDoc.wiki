# `$grid.setEditRule` 使用说明

## 1. 作用

`$grid.setEditRule` 用来在运行时给 jqGrid 某一列设置或修改编辑校验规则。

项目当前实现本质上是直接修改该列的 `colModel[i].editrules`：

```js
$grid.setEditRule(colName, rules);
```

等价逻辑：

```js
colModel[i].editrules = rules;
```

这意味着：

1. `setEditRule` 是整对象替换，不是增量合并。
2. jqGrid 原生支持的 `editrules` 项，都可以直接传给它。
3. 项目里定义的自定义校验函数，也可以通过 `custom + custom_func` 接入。

项目实现位置：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/js/fapcontrol.min.js`

## 2. 方法签名

```js
$grid.setEditRule(columnName, editRules);
```

参数说明：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `columnName` | `string` | 列名，对应 `colModel.name` |
| `editRules` | `object` | jqGrid 的 `editrules` 配置对象 |

示例：

```js
$grid.setEditRule("quantity", { required: true });
```

## 3. 一个很重要的特点：后设置会覆盖前设置

下面这种写法是错误示范：

```js
$grid.setEditRule("quantity", { required: true });
$grid.setEditRule("quantity", { custom: true, custom_func: $.jqgrid_custom_validate.gtZero });
```

最终只会保留第二个对象，前面的 `required: true` 会被覆盖。

正确写法应该一次传完整：

```js
$grid.setEditRule("quantity", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});
```

## 4. jqGrid 原生支持的校验项

根据当前项目打包进去的 Guriddo jqGrid 5.2.0，以及官方编辑文档，`editrules` 常用校验项如下：

| 校验项 | 类型 | 说明 |
| --- | --- | --- |
| `required` | `boolean` | 必填校验 |
| `number` | `boolean` | 必须为数字 |
| `integer` | `boolean` | 必须为整数 |
| `minValue` | `number` | 最小值限制 |
| `maxValue` | `number` | 最大值限制 |
| `email` | `boolean` | 邮箱格式校验 |
| `url` | `boolean` | URL 格式校验 |
| `date` | `boolean` | 日期格式校验 |
| `time` | `boolean` | 时间格式校验，支持 `hh:mm`，可带 `am/pm` |
| `custom` | `boolean` | 启用自定义校验 |
| `custom_func` | `function` | 自定义校验函数 |

官方参考：

- https://guriddo.net/documentation/guriddo/javascript/user-guide/editing/

## 5. 所有校验项的 Demo

### 5.1 `required`

```js
$grid.setEditRule("supplier", {
    required: true
});
```

适用场景：

- 供应商不能为空
- 业务类型不能为空
- 发票号码不能为空

### 5.2 `number`

```js
$grid.setEditRule("price", {
    number: true
});
```

适用场景：

- 单价
- 金额
- 税率

### 5.3 `integer`

```js
$grid.setEditRule("sortBy", {
    integer: true
});
```

适用场景：

- 排序号
- 数量只能录入整数的场景

### 5.4 `minValue`

```js
$grid.setEditRule("discount", {
    number: true,
    minValue: 0
});
```

适用场景：

- 折扣不能小于 0
- 数量不能小于 1

### 5.5 `maxValue`

```js
$grid.setEditRule("discount", {
    number: true,
    maxValue: 100
});
```

适用场景：

- 折扣率不能大于 100
- 百分比类输入

### 5.6 `email`

```js
$grid.setEditRule("email", {
    email: true
});
```

适用场景：

- 联系邮箱

### 5.7 `url`

```js
$grid.setEditRule("website", {
    url: true
});
```

适用场景：

- 官网地址
- 外链地址

注意：

- jqGrid 对 URL 的校验比较严格，通常要求带协议头，如 `http://` 或 `https://`

### 5.8 `date`

```js
$grid.setEditRule("planDate", {
    date: true
});
```

适用场景：

- 计划日期
- 到期日期

说明：

- jqGrid 会结合列的日期格式处理
- 如果列配置了 `formatoptions.newformat` 或 `datefmt`，会按对应格式校验

### 5.9 `time`

```js
$grid.setEditRule("startTime", {
    time: true
});
```

适用场景：

- 开始时间
- 结束时间

说明：

- 当前 jqGrid 支持 `hh:mm`
- 可选 `am/pm`

### 5.10 `custom + custom_func`

```js
$grid.setEditRule("quantity", {
    custom: true,
    custom_func: function (value, colName) {
        if (parseFloat(value) <= 0) {
            return [false, colName + "必须大于0"];
        }
        return [true, ""];
    }
});
```

这是项目里最常用的方式，适合处理业务规则。

## 6. `custom_func` 的返回值与参数

### 6.1 返回值

自定义函数必须返回数组：

```js
[true, ""]
```

或：

```js
[false, "错误信息"]
```

含义：

| 返回值 | 含义 |
| --- | --- |
| `[true, ""]` | 校验通过 |
| `[false, "错误信息"]` | 校验失败，显示错误信息 |

### 6.2 当前项目里实际可用的参数

在项目当前打包脚本里，自定义校验函数会按下面方式调用：

```js
custom_func.call(grid, value, colName, colIndex, colModel, rowid)
```

也就是说，除了 jqGrid 官方文档中常见的 `value`、`colName` 外，当前项目实际上还能拿到：

| 参数 | 说明 |
| --- | --- |
| `value` | 当前输入值 |
| `colName` | 当前列名或列标题文本 |
| `colIndex` | 当前列索引 |
| `colModel` | 当前列的 `colModel` 配置 |
| `rowid` | 当前编辑行的行 ID |
| `this` | 当前 grid 对象 |

所以你可以在自定义校验里直接读当前行、当前列，甚至发起数据存在性检查。

## 7. 项目内置的自定义校验器

项目内已经在 `$.jqgrid_custom_validate` 里扩展了几个常用校验器，位置：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/js/fapcontrol.min.js`

### 7.1 `$.jqgrid_custom_validate.mobile`

手机号格式校验。

```js
$grid.setEditRule("mobile", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.mobile
});
```

说明：

- 允许空值
- 非空时校验中国大陆手机号格式

### 7.2 `$.jqgrid_custom_validate.gtZero`

必须大于 0。

```js
$grid.setEditRule("quantity", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});
```

适用场景：

- 数量
- 单价
- 金额

### 7.3 `$.jqgrid_custom_validate.notNullUnique`

非空且唯一。

```js
$grid.setEditRule("supplier", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.notNullUnique
});
```

说明：

1. 值不能为空
2. 当前 grid 中不能重复
3. 服务端数据中也不能重复

适用场景：

- 编码
- 名称
- 供应商等唯一字段

### 7.4 `$.jqgrid_custom_validate.nullUnique`

允许空值，但如果填写了就必须唯一。

```js
$grid.setEditRule("code", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.nullUnique
});
```

适用场景：

- 选填编码
- 选填外部编号

## 8. 推荐的组合写法

### 8.1 必填 + 大于 0

```js
$grid.setEditRule("quantity", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});
```

### 8.2 必填 + 数字 + 最小值

```js
$grid.setEditRule("price", {
    required: true,
    number: true,
    minValue: 0.01
});
```

### 8.3 必填 + 整数 + 区间限制

```js
$grid.setEditRule("sortBy", {
    required: true,
    integer: true,
    minValue: 1,
    maxValue: 9999
});
```

### 8.4 必填 + 自定义最大值限制

```js
$grid.setEditRule("quantity", {
    required: true,
    custom: true,
    custom_func: function (value, colName, colIndex, colModel, rowid) {
        var maxQuantity = 100;
        if (parseFloat(value) > maxQuantity) {
            return [false, colName + "不能大于" + maxQuantity];
        }
        return [true, ""];
    }
});
```

### 8.5 允许空，但填写后必须是合法邮箱

```js
$grid.setEditRule("email", {
    email: true
});
```

### 8.6 允许空，但填写后必须唯一

```js
$grid.setEditRule("outerCode", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.nullUnique
});
```

## 9. 项目中的真实示例

### 9.1 数量和单价必须大于 0

文件：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/Scripts/PluginGrid/Crm/crmsuborderproduct.js`

代码：

```js
$grid.setEditRule("quantity", { custom: true, custom_func: $.jqgrid_custom_validate.gtZero });
$grid.setEditRule("prodPrice", { custom: true, custom_func: $.jqgrid_custom_validate.gtZero });
```

### 9.2 退货数量不能大于可退数量

文件：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/Scripts/PluginGrid/Crm/crmsubreturnproduct.js`

代码：

```js
$grid.setEditRule("quantity", {
    custom: true,
    custom_func: function (value, label, index) {
        if (parseFloat(value) > maxQuantity) {
            return [false, label + "不能大于" + maxQuantity];
        } else {
            return [true, ""];
        }
    }
});
```

### 9.3 在特定页面状态下将字段改成必填

文件：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/Scripts/PluginGrid/Sc/scsubmaterials.js`

代码：

```js
if (url.toLowerCase().includes("workflow/business/apply")) {
    $grid.setEditRule("supplier", { required: true });
}
```

### 9.4 非空且唯一

文件：

- `samples/Eis.WebHost/bin/Release/net9.0/publish/wwwroot/Scripts/PluginGrid/Fap/faptestdemochild.js`

代码：

```js
$grid.setEditRule("supplier", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.notNullUnique
});
```

## 10. 推荐使用时机

### 10.1 固定规则

如果某列无论何时都使用同一套规则，建议在 grid 初始化完成后统一设置：

```js
$grid.setEditRule("quantity", {
    required: true,
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});
```

### 10.2 依赖页面状态的规则

建议放在：

- `onLoadCompleteEvent`
- `onGridCompleteEvent`
- 外部页面状态切换逻辑

### 10.3 依赖当前行数据的规则

建议放在：

- `onInlineEditRowEvent`

例如：

```js
$grid.onInlineEditRowEvent(function (obj, rowid, opt) {
    var maxQuantity = 50;
    $grid.setEditRule("quantity", {
        custom: true,
        custom_func: function (value, colName) {
            if (parseFloat(value) > maxQuantity) {
                return [false, colName + "不能大于" + maxQuantity];
            }
            return [true, ""];
        }
    });
});
```

## 11. 常见坑

### 11.1 用的是列名，不是标题

正确：

```js
$grid.setEditRule("quantity", { required: true });
```

错误：

```js
$grid.setEditRule("数量", { required: true });
```

### 11.2 多次调用会覆盖

错误：

```js
$grid.setEditRule("price", { required: true });
$grid.setEditRule("price", { number: true });
```

正确：

```js
$grid.setEditRule("price", {
    required: true,
    number: true
});
```

### 11.3 `custom: true` 时必须提供 `custom_func`

错误：

```js
$grid.setEditRule("quantity", {
    custom: true
});
```

正确：

```js
$grid.setEditRule("quantity", {
    custom: true,
    custom_func: $.jqgrid_custom_validate.gtZero
});
```

### 11.4 自定义校验函数必须返回数组

错误：

```js
custom_func: function (value) {
    return false;
}
```

正确：

```js
custom_func: function (value) {
    return [false, "值不合法"];
}
```

### 11.5 如果规则依赖当前行，不要全局写死

例如“本行数量不能大于该行对应产品的最大值”，就应该在进入行编辑时重新设置。

## 12. 一个完整 Demo

```js
$grid.onGridCompleteEvent(function () {
    $grid.setEditRule("supplier", {
        required: true
    });

    $grid.setEditRule("quantity", {
        required: true,
        custom: true,
        custom_func: $.jqgrid_custom_validate.gtZero
    });

    $grid.setEditRule("email", {
        email: true
    });
});

$grid.onInlineEditRowEvent(function (obj, rowid, opt) {
    var maxQuantity = 100;

    $grid.setEditRule("quantity", {
        required: true,
        custom: true,
        custom_func: function (value, colName, colIndex, colModel, rowid) {
            if (parseFloat(value) <= 0) {
                return [false, colName + "必须大于0"];
            }
            if (parseFloat(value) > maxQuantity) {
                return [false, colName + "不能大于" + maxQuantity];
            }
            return [true, ""];
        }
    });
});
```

## 13. 小结

`$grid.setEditRule` 的核心要点只有三条：

1. 它本质上就是替换列的 `editrules`
2. jqGrid 原生校验项和项目自定义校验器都能用
3. 动态业务规则优先放到 `onInlineEditRowEvent` 中设置

如果后续要扩展新的通用校验，建议统一加到：

- `$.jqgrid_custom_validate`

这样业务脚本就可以直接复用。

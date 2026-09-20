# jqGrid `filters` 过滤条件说明

本文档说明项目中 jqGrid 高级查询使用的 `filters` 数据结构、逻辑分组、操作符，以及前端到后端的解析过程。适用于 `DataGridModel.filters`、jqGrid 查询参数和 `$.dataFiltersEditor()` 条件编辑器产生的过滤条件。

相关实现：

- 前端 jqGrid：`samples/Eis.WebHost/wwwroot/Content/JqGrid/jquery.jqGrid.src.js`
- MVC 请求模型：`src/Eis.AspNetCore/ViewModel/MvcFilters.cs`
- 后端过滤模型与操作符：`src/EIS.Infrastructure/DbAccess/Filter/`
- SQL 参数构建：`src/EIS.Infrastructure/DbAccess/Contrib/SqlTemplateParser.cs`

> **JSON 与 JSONC：** 本文带 `//` 注释的示例是 JSONC，仅用于阅读。发送 HTTP 请求或保存配置时，必须删除注释并使用合法 JSON。

## 1. `filters` 的基本结构

一个过滤条件组由三部分组成：

- `groupOp`：当前组内条件之间的逻辑关系，取值为 `AND` 或 `OR`；
- `rules`：当前组的普通规则数组；
- `groups`：嵌套的子条件组数组，可继续递归嵌套。

```jsonc
{
  "groupOp": "AND", // 当前组内的规则和子组都用 AND 连接
  "rules": [
    { "field": "BillStatus", "op": "eq", "data": "PASSED" },
    { "field": "BillDate", "op": "ge", "data": "2026-01-01" }
  ],
  "groups": [
    {
      "groupOp": "OR",
      "rules": [
        { "field": "DeptUid", "op": "eq", "data": "D001" },
        { "field": "DeptUid", "op": "eq", "data": "D002" }
      ],
      "groups": []
    }
  ]
}
```

上例的逻辑可表示为：

```text
BillStatus = 'PASSED'
AND BillDate >= '2026-01-01'
AND (DeptUid = 'D001' OR DeptUid = 'D002')
```

后端构建条件时，会将当前组的 `rules` 和每一个 `groups` 子组一起，以**当前组**的 `groupOp` 连接，并为每层分组补上括号。因此，嵌套分组能准确表达优先级。

### 1.1 顶层字段表

| 字段 | 类型 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- | --- |
| `groupOp` | `string` | 建议 | 当前组逻辑运算符：`AND` / `OR`。 | `"AND"` |
| `rules` | `array` | 建议 | 当前组的普通过滤规则。空数组使用 `[]`。 | `[{ "field": "Status", "op": "eq", "data": "1" }]` |
| `groups` | `array` | 建议 | 子过滤组；每一项仍是一个完整 `filters` 对象。空数组使用 `[]`。 | `[{ "groupOp": "OR", "rules": [] }]` |

虽然 jqGrid 初始化时可自动补出空的 `rules`、`groups`，但业务代码和持久化配置建议始终显式传递这两个数组，避免不同调用方式产生差异。

### 1.2 `rules` 规则字段表

| 字段 | 类型 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- | --- |
| `field` | `string` | 是 | 要过滤的业务字段/元数据列名。建议使用页面或表元数据定义的列，不要直接拼接用户输入。 | `"BillStatus"` |
| `op` | `string` | 是 | 操作符代码，见[第 2 节](#2-操作符对照表)。 | `"in"` |
| `data` | 值或字符串 | 通常是 | 参与比较的值。`nu`、`nn` 不使用该值；`in`、`ni` 可传逗号分隔字符串。 | `"PASSED,PROCESSING"` |
| `subQuery` | `object` | 否 | 子查询定义。存在时由子查询结果参与当前规则，见[第 5 节](#5-子查询-subquery)。 | `{ "tn": "...", "cn": "..." }` |

> 对经由 `MvcFilters` 绑定的页面模型，`data` 的 MVC 属性类型为 `string?`。为了获得最一致的配置和传输结果，推荐将日期、枚举、ID、数值等条件值写成字符串；后续 SQL 参数构建会依据字段元数据转换到数据库字段类型。

## 2. 操作符对照表

项目后端支持下表 16 个 jqGrid 操作符。`op` 会先按 `SqlOperatorAliasAttribute` 的别名映射为 C# `SqlOperator`，再取得对应 SQL 运算符，并作为参数化查询条件的一部分处理。

| `op` | jqGrid/业务含义 | C# `SqlOperator` | SQL 语义 | `data` 处理与写法示例 |
| --- | --- | --- | --- | --- |
| `eq` | 等于 | `Equal` | `=` | 普通单值。如 `{ "field": "BillStatus", "op": "eq", "data": "PASSED" }`。 |
| `ne` | 不等于 | `NotEqual` | `!=` | 普通单值。如 `data: "CLOSED"`。 |
| `lt` | 小于 | `Less` | `<` | 数字、日期等可比较的单值。如 `data: "100"`。 |
| `le` | 小于等于 | `LessOrEqual` | `<=` | 数字、日期等单值。如 `data: "2026-12-31"`。 |
| `gt` | 大于 | `Greater` | `>` | 数字、日期等单值。如 `data: "0"`。 |
| `ge` | 大于等于 | `GreaterOrEqual` | `>=` | 数字、日期等单值。如 `data: "2026-01-01"`。 |
| `bw` | 开始于 | `BeginWith` | `like` | 后端将值格式化为 `data%`。如 `data: "SO"`，匹配以 `SO` 开头的值。 |
| `bn` | 非开始于 | `NotBeginWith` | `not like` | 后端将值格式化为 `data%`。如 `data: "TEST"`。 |
| `in` | 在集合中 | `In` | `in` | 字符串按逗号拆分；如 `data: "PASSED,PROCESSING"`。也可由底层 `Filters` 使用数组值。 |
| `ni` | 不在集合中 | `NotIn` | `not in` | 字符串按逗号拆分；如 `data: "DRAFT,VOID"`。 |
| `ew` | 结束于 | `EndWith` | `like` | 后端将值格式化为 `%data`。如 `data: ".pdf"`。 |
| `en` | 非结束于 | `NotEndWith` | `not like` | 后端将值格式化为 `%data`。如 `data: ".tmp"`。 |
| `cn` | 包含 | `Contains` | `like` | 后端将值格式化为 `%data%`。如 `data: "合同"`。 |
| `nc` | 不包含 | `NotContain` | `not like` | 后端将值格式化为 `%data%`。如 `data: "测试"`。 |
| `nu` | 为空 | `Null` | `is null` | 不创建值参数，`data` 可省略或传空字符串。 |
| `nn` | 不为空 | `NotNull` | `is not null` | 不创建值参数，`data` 可省略或传空字符串。 |

### 2.1 操作符解析规则

操作符的代码、后端枚举和 SQL 表达式是固定映射关系。例如：

```text
"cn" → SqlOperator.Contains → "like" → 参数值 "%<data>%"
"in" → SqlOperator.In       → "in"   → 逗号分隔值转换为数组参数
"nu" → SqlOperator.Null     → "is null"，无参数值
```

处理细节如下：

1. `eq`、`ne`、比较操作符会将值按字段元数据转换为目标数据库类型。
2. `bw` / `bn`、`ew` / `en`、`cn` / `nc` 由后端添加 `%` 通配符；调用端应传入原始查询词，而不是自行再拼 `%`。
3. `in` / `ni` 的字符串值使用逗号拆分，并逐项按字段类型转换。因此推荐 `"A,B,C"` 这种格式，不要用单引号包裹每个值。
4. `nu` / `nn` 直接生成 `is null` / `is not null`，不会附加 `data` 参数。
5. 当规则值为 `null` 且没有 `subQuery` 时，后端会将 `ne` 规范化为 `nn`，其他操作符规范化为 `nu`。业务代码仍应明确使用 `nu` 或 `nn`，使条件意图清晰。

### 2.2 jqGrid 原生但当前后端未映射的操作符

项目内 jqGrid 的高级搜索界面还包含 `bt`（between，范围）选项，但后端 `SqlOperator` **没有** `bt` 映射。不要将 `bt` 直接提交给本项目的后端过滤模型。

如果要实现范围查询，请拆为两条规则：

```json
{
  "groupOp": "AND",
  "rules": [
    { "field": "Amount", "op": "ge", "data": "100" },
    { "field": "Amount", "op": "le", "data": "500" }
  ],
  "groups": []
}
```

> **重要：未知 `op` 的后果。** `MvcFilters` 与 `SqlOperatorJsonConverter` 在找不到操作符别名时会回退为 `Equal`（`eq`），而不是抛出错误。因此客户端必须仅使用本表支持的代码，并建议在保存公共查询或接收外部条件时额外校验 `op` 白名单。

## 3. 常用条件示例

### 3.1 状态、日期范围和集合过滤

下面条件筛选：日期处于 2026 年、申请人为指定人员，并且单据状态为 `PASSED` 或 `PROCESSING`。

```js
const filters = {
    groupOp: "AND",
    rules: [
        { field: "CardDate", op: "ge", data: "2026-01-01" },
        { field: "CardDate", op: "le", data: "2026-12-31" },
        { field: "AppEmpUid", op: "eq", data: "10001" },
        { field: "BillStatus", op: "in", data: "PASSED,PROCESSING" }
    ],
    groups: []
};
```

作为 `DataGridModel` 配置时可直接放入 `filters`：

```js
const gridModel = {
    ctrlId: "grid-card",
    table: "TmBizRecard",
    columns: "*",
    filters: filters
};
```

### 3.2 嵌套 `AND` / `OR`

下面条件的含义是：已启用，且（所属部门为 `D001` 或 `D002`）。

```js
const filters = {
    groupOp: "AND",
    rules: [
        { field: "Enabled", op: "eq", data: "1" }
    ],
    groups: [
        {
            groupOp: "OR",
            rules: [
                { field: "DeptUid", op: "eq", data: "D001" },
                { field: "DeptUid", op: "eq", data: "D002" }
            ],
            groups: []
        }
    ]
};
```

不要把所有规则都放在同一层然后期待 SQL 自行推断优先级；需要括号时必须使用 `groups`。

### 3.3 空值判断

```js
const emptyFilters = {
    groupOp: "AND",
    rules: [
        { field: "ApproveTime", op: "nu", data: "" },
        { field: "BillNo", op: "nn", data: "" }
    ],
    groups: []
};
```

空值判断应使用 `nu` / `nn`，不要写 `eq` + `null`，也不要用空字符串替代数据库 `NULL` 的业务含义。

### 3.4 字符串模糊匹配

```js
const textFilters = {
    groupOp: "AND",
    rules: [
        { field: "BillNo", op: "bw", data: "SO" }, // SO%
        { field: "CustomerName", op: "cn", data: "科技" }, // %科技%
        { field: "FileName", op: "ew", data: ".pdf" } // %.pdf
    ],
    groups: []
};
```

## 4. 使用 `$.groups()` 构造条件

项目提供 `$.groups(gop)` 简化嵌套条件的构造。其返回对象支持：

| 方法 | 参数 | 作用 |
| --- | --- | --- |
| `rule(field, op, data)` | 字段、操作符、值 | 向当前组追加一条规则。 |
| `groups(groupFilters)` | 子组 `filters` 对象 | 向当前组追加一个嵌套分组。 |
| `getFilters()` | 无 | 返回最终的 `filters` 对象。 |

示例：

```js
const deptGroup = $.groups("OR")
    .rule("DeptUid", "eq", "D001")
    .rule("DeptUid", "eq", "D002")
    .getFilters();

const filters = $.groups("AND")
    .rule("Enabled", "eq", "1")
    .rule("BillStatus", "in", "PASSED,PROCESSING")
    .groups(deptGroup)
    .getFilters();
```

等价逻辑：

```text
Enabled = '1'
AND BillStatus IN ('PASSED', 'PROCESSING')
AND (DeptUid = 'D001' OR DeptUid = 'D002')
```

## 5. 子查询 `subQuery`

单条规则可通过 `subQuery` 以子查询结果进行比较。前端字段名必须是 `subQuery`，包含以下成员：

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `tn` | 子查询表名 | `"MetaDataTable"` |
| `cn` | 子查询返回列名 | `"TableName"` |
| `filters` | 应用于子查询表的过滤条件；可省略 | `{ "groupOp": "AND", "rules": [...] }` |

例如，筛选 `OriEntityName` 属于元数据表中、且 `MainTable` 等于当前表名的记录：

```js
const tableName = "AppContract";
const filters = {
    groupOp: "OR",
    rules: [
        { field: "OriEntityName", op: "eq", data: tableName },
        {
            field: "OriEntityName",
            op: "in",
            subQuery: {
                tn: "MetaDataTable",
                cn: "TableName",
                filters: {
                    groupOp: "AND",
                    rules: [
                        { field: "MainTable", op: "eq", data: tableName }
                    ],
                    groups: []
                }
            }
        }
    ],
    groups: []
};
```

后端会生成与下列结构相同的条件（字段和表名会按实际数据库方言/命名规则处理）：

```sql
OriEntityName IN (
    SELECT TableName
    FROM MetaDataTable
    WHERE (MainTable = @P_0) AND <逻辑删除条件>
)
```

`subQuery` 存在时，当前规则使用 `op` 与子查询结果比较；通常应使用 `in` 或 `ni`。应仅使用系统允许的业务表、列和过滤字段，避免把不受信任的表名或列名直接作为条件配置。

> 后端内部 `FilterRule` 的序列化属性名为 `query`，但 MVC 输入 DTO 使用的是 `subQuery`。前端 jqGrid / `DataGridModel` 配置请使用 `subQuery`。

## 6. 高级条件编辑器 `$.dataFiltersEditor()`

`$.dataFiltersEditor(title, table, initFilters, okCallback, clearCallback, saveCallback)` 会打开 jqGrid 高级查询界面，支持添加规则和多层分组。

```js
$.dataFiltersEditor(
    "查询条件",
    "AppContract",
    JSON.stringify(filters),
    (filtersJson, displaySql) => {
        // filtersJson：JSON 字符串；为空时表示没有条件。
        // displaySql：jqGrid 生成的显示用 SQL 文本。
        $("#DataFilter").val(filtersJson);
    },
    () => $("#DataFilter").val("")
);
```

编辑器确认时的回调参数说明：

| 参数 | 内容 | 建议用途 |
| --- | --- | --- |
| 第 1 个参数 | `filters ? JSON.stringify(filters) : ''` | 保存/提交过滤条件 JSON。 |
| 第 2 个参数 | `jqFilter.jqFilter('toSQLString')` | 展示或辅助编辑时参考。 |

**不要**将 `toSQLString()` 返回的前端 SQL 作为可信 SQL 直接拼接或执行。应将第一个参数的 `filters` JSON 提交给后端，由后端结合元数据、字段类型和参数化机制构建查询。

## 7. 后端解析与 SQL 构建流程

以下是项目内条件从前端到查询的主要路径：

1. 前端传入 `filters` 对象，或由高级条件编辑器得到 JSON 字符串。
2. `DataGridModel.Filters` 使用 `MvcFilters` 接收；其中 `groupOp`、`rules`、`groups` 按 JSON 属性名绑定。
3. `MvcFilters.ToFilters()` 递归转换为基础设施层的 `Filters`：
   - `groupOp` 解析为 `LogicalOperator.AND` 或 `LogicalOperator.OR`；
   - `op` 根据别名映射为 `SqlOperator`；
   - `subQuery` 转为内部 `SubQuery`；
   - 每一个 `groups` 子组继续递归转换。
4. 查询构建器遍历规则和子组，为每一层加括号，以该层的 `groupOp` 连接。
5. 对非 `nu` / `nn` 条件，构建器创建参数名（如 `@P_0`），按列元数据转换值，并对 `like`、`in` 等操作符进行值格式化。
6. 最终 SQL 使用字段名和受控操作符生成结构，业务值通过参数集合传入，而非直接将 `data` 拼入 SQL 文本。

对应关系如下：

| 前端结构 | MVC / 领域模型 | SQL 构建行为 |
| --- | --- | --- |
| `groupOp: "AND"` | `LogicalOperator.AND` | 当前组中的规则、子组用 `AND` 连接。 |
| `rules[].field` | `FilterRule.Field` | 与元数据列匹配，处理字段命名、参照列等。 |
| `rules[].op` | `FilterRule.Op` / `SqlOperator` | 根据本文件操作符表决定 SQL 运算符和数据格式。 |
| `rules[].data` | `FilterRule.Data` | 转换为列类型后作为查询参数。 |
| `groups[]` | `Filters.Groups` | 递归生成带括号的子条件。 |
| `rules[].subQuery` | `FilterRule.SubQuery` | 构造 `IN (SELECT ...)` 等子查询条件。 |

## 8. 使用约束与常见问题

### 8.1 字段名称和操作符必须受控

- `field` 应来自表元数据、固定页面配置或后端白名单，不应由用户任意输入。
- `op` 仅使用[第 2 节](#2-操作符对照表)的 16 个代码；未知代码在当前实现中会静默回退为 `eq`，容易造成查询结果偏差。
- 子查询的 `tn`、`cn` 也应使用可信配置，不要直接使用不受信任的客户端输入。

### 8.2 `in` / `ni` 不要手写 SQL 列表

正确：

```json
{ "field": "BillStatus", "op": "in", "data": "PASSED,PROCESSING" }
```

不推荐：

```json
{ "field": "BillStatus", "op": "in", "data": "'PASSED','PROCESSING'" }
```

后者会把引号本身当作数据的一部分，且绕开项目已有的值转换逻辑。

### 8.3 模糊匹配不要重复添加 `%`

正确：

```json
{ "field": "BillNo", "op": "cn", "data": "SO" }
```

后端会产生匹配值 `%SO%`。若传入 `%SO%`，实际参数会变成 `%%SO%%`；虽然某些数据库仍能匹配，但表达不清晰，也会造成条件配置不可控。

### 8.4 日期与数值

- 日期应使用与字段元数据及业务接口一致的格式，通常建议使用明确字符串，如 `"2026-01-01"` 或 `"2026-01-01 08:30:00"`。
- 数值、主键、枚举等值由后端按字段元数据转换；不要把显示文本当作数据库字段值。
- 范围条件使用 `ge` + `le`（或 `gt` + `lt`）两条规则表达。

### 8.5 空条件与空数组

无筛选条件时可传：

```json
{
  "groupOp": "AND",
  "rules": [],
  "groups": []
}
```

也可以在高级条件编辑器回调中保存空字符串，表示未设置过滤器。调用方应统一约定一种保存方式，并在读取时正确处理空值。

## 9. 速查模板

```js
const filters = {
    groupOp: "AND",
    rules: [
        // 单值比较
        { field: "Status", op: "eq", data: "PASSED" },

        // 字符串包含：后端自动补成 %合同%
        { field: "Title", op: "cn", data: "合同" },

        // 多值集合：后端按逗号拆分
        { field: "Type", op: "in", data: "A,B,C" },

        // 非空：data 无实际作用
        { field: "ApproveTime", op: "nn", data: "" }
    ],
    groups: [
        {
            // 括号中的 OR 条件
            groupOp: "OR",
            rules: [
                { field: "DeptUid", op: "eq", data: "D001" },
                { field: "DeptUid", op: "eq", data: "D002" }
            ],
            groups: []
        }
    ]
};
```

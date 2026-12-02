# DataFormModel 与 DataGridModel 前端 JSON 使用说明

本文档用于说明 `DataFormModel` 与 `DataGridModel` 在前端交互中的 JSON 结构、字段含义、典型用法和示例写法，便于接口联调与页面配置。

## 1. 适用模型

- [DataFormModel.cs](../src/Eis.AspNetCore/ViewModel/DataFormModel.cs)
- [DataGridModel.cs](../src/Eis.AspNetCore/ViewModel/DataGridModel.cs)
- [FormStatus](../src/Eis.AspNetCore/Controls/DataForm/DataFormOptions.cs)
- [RowSaveModel](../src/Eis.AspNetCore/Controls/JqGrid/Enums/RowSaveModel.cs)
- [OperationButtons](../src/Eis.AspNetCore/Controls/JqGrid/Enums/OperationButtons.cs)

其中：
- `DataFormModel`：用于描述主表单。
- `DataGridModel`：用于描述表格配置，可单独使用，也可作为 `DataFormModel.subGrids` 的元素使用。
- `FormStatus`：表单状态枚举，常用值为 `Add`、`Edit`、`View`。
- `RowSaveModel`：行保存方式枚举，取值为 `Server`、`Client`，对应 `DataGridModel.saveModel`。
- `OperationButtons`：表格工具栏/操作按钮枚举，支持位运算组合。

## 2. DataFormModel 说明

### 2.1 作用

`DataFormModel` 用于前端表单初始化、回显、编辑控制、字段显示控制，以及子表 `subGrids` 的组织。

常见用途：
- 页面首次加载时初始化主表单。
- 根据状态切换新增、编辑、查看模式。
- 指定哪些字段只读、必填、隐藏、可编辑。
- 组织一个主表对应多个子表的展示结构。

### 2.2 关键字段说明

| 字段 | 类型/默认值 | 说明 |
| --- | --- | --- |
| `ctrlId` | `string`，必填 | 表单控件唯一标识，模型使用 `required`。 |
| `formStatus` | `FormStatus`，未赋值为 `0` | 应明确传入 `Add` / `Edit` / `View`；`0` 不是有效的枚举成员。 |
| `id` | `long?`，默认 `null` | 主表数值主键。编辑、查看时 `id` 与 `fid` 至少提供一个；同时提供时，当前表单入口优先按 `id` 查询。大整数应按项目约定用字符串传递，避免 JavaScript 精度损失。 |
| `fid` | `string?`，默认 `null` | 主表记录的业务唯一标识；按 `fid` 查询时使用，也用于子表关联。 |
| `tableName` | `string`，必填 | 主表表名，模型使用 `required`。 |
| `colNames` | `string`，默认 `"*"` | 需要处理的列，逗号分隔；`"*"` 使用默认列集。 |
| `isDesensitization` | `bool`，默认 `true` | 是否脱敏。 |
| `showGroups` | `bool`，默认 `true` | 是否显示表单分组。 |
| `timePoint` | `long?`，默认 `null` | 历史时刻，适合支持历史追踪的数据表。 |
| `readonlyCols` | `List<string>`，默认 `[]` | 按查看模式呈现、不能编辑的列。 |
| `disabledCols` | `List<string>`，默认 `[]` | 编辑状态下禁用的列。 |
| `editableCols` | `List<string>`，默认 `[]` | 可编辑列。 |
| `hiddenCols` | `List<string>`，默认 `[]` | 隐藏列。 |
| `requiredCols` | `List<string>`，默认 `[]` | 必填列。 |
| `showableCols` | `List<string>`，默认 `[]` | 可见列。 |
| `defaultData` | `IDictionary<string, object?>?`，默认 `null` | 新增表单的默认值字典，值可为字符串、数值、布尔值、对象、数组或 `null`；当前表单入口仅在 `formStatus = "Add"` 时应用。 |
| `hasSubTable` | `bool`，默认 `false` | 是否自动加载元数据配置的子表，不影响显式配置的 `subGrids`。 |
| `isTab` | `bool`，默认 `true` | 子表是否按 Tab 页签展示。 |
| `subGrids` | `List<DataGridModel>`，默认 `[]` | 显式配置的子表集合；每一项都是一个 `DataGridModel`。 |

`hasSubTable = true` 时，系统配置的子表会与显式 `subGrids` 一起加入最终展示列表；`false` 时只加载显式配置。配置同一子表时应避免重复加入。

`id` 与 `fid` 的查询选择不等于子表关联：当前自动子表及默认子表过滤仍使用传入的 `fid`。需要关联子表时应同时提供正确的 `fid`，或显式配置子表 `filters`。

### 2.3 DataFormModel JSON 示例

> 注意：下面示例为前端阅读友好的 JSONC 风格，带中文注释。若直接给接口使用，请删除注释。

```jsonc
{
  "ctrlId": "frmContract", // 表单控件ID，前端用于区分当前表单实例
  "formStatus": "Edit", // 表单状态：Add / Edit / View
  "id": null, // 数值主键；本例按 fid 查询
  "fid": "8a7f3c1d9e6b4a2f", // 主表数据主键ID
  "tableName": "AppContract", // 主表表名
  "colNames": "ContractNo,ContractName,CustomerName,SignDate,Amount,Remark", // 需要处理的列，逗号分隔；默认可为 "*"
  "isDesensitization": true, // 是否脱敏
  "showGroups": true, // 是否显示分组
  "timePoint": null, // 历史时刻；如支持历史版本查看可传时间戳，否则为 null
  "readonlyCols": ["ContractNo"], // 只读列
  "disabledCols": ["CustomerName"], // 禁用列
  "editableCols": ["ContractName", "SignDate", "Amount", "Remark"], // 可编辑列
  "hiddenCols": ["CreateTime", "CreateUser"], // 隐藏列
  "requiredCols": ["ContractName", "CustomerName", "SignDate"], // 必填列
  "showableCols": ["ContractNo", "ContractName", "CustomerName", "SignDate", "Amount", "Remark"], // 可显示列
  "defaultData": {
    "SignDate": "2026-06-18",
    "Amount": 0,
    "Remark": ""
  },
  "hasSubTable": true, // true 时系统配置的子表会自动加入 subGrids；false 时仍会加载 subGrids 中手工配置的表格
  "isTab": true, // 子表是否按 Tab 页签展示
  "subGrids": [
    {
      "title": "合同明细",
      "description": "合同产品明细列表",
      "ctrlId": "gridContractItems",
      "table": "AppContractItem",
      "columns": "ProductName,Spec,Qty,Price,TotalAmount",
      "filters": null,
      "multiSelection": false,
      "showSearchBar": false,
      "showPager": true,
      "shrink": true, // 列宽随表格宽度按比例调整
      "rows": 10,
      "reportGridUid": null,
      "operationButtons": 285,
      "rowEdit": true,
      "saveModel": "Server",
      "isSubGrid": true,
      "hasOperCol": true,
      "defaultData": {
        "Qty": "1",
        "Price": "0",
        "TotalAmount": "0"
      },
      "initRowDatas": null, // rowEdit=true 时可预置初始行，通常配合 saveModel="Client"
      "readonlyCols": [],
      "disabledCols": [],
      "editableCols": ["ProductName", "Spec", "Qty", "Price", "TotalAmount"],
      "hiddenCols": [],
      "requiredCols": ["ProductName", "Qty"],
      "showableCols": ["ProductName", "Spec", "Qty", "Price", "TotalAmount"],
      "orderbyAsc": null,
      "orderBy": "ProductName asc",
      "orderbyDesc": null,
      "showSummaryFooter": true,
      "grouping": null // 不分组；需要分组时传入下方 3.5 的配置对象
    }
  ]
}
```

## 3. DataGridModel 说明

### 3.1 作用

`DataGridModel` 是一个独立的重要模型，不只是 `subGrids` 的子项。

它既可以：
- 作为 `DataFormModel.subGrids` 的元素，用于定义主表下的子表。

也可以：
- 单独作为一个表格模型使用，用于列表页面、弹窗表格、选择器表格或明细表格配置。

因此，在前端联调中，`DataGridModel` 应该被当作一个主要说明项单独理解。

### 3.2 典型使用场景

- 主表下的子表明细。
- 页面中的独立数据表格。
- 弹窗中的可编辑明细表。
- 可导入导出、可复制、可批量编辑的业务列表。

### 3.3 关键字段说明

| 字段 | 类型/默认值 | 说明 |
| --- | --- | --- |
| `title` | `string?`，默认 `null` | 表格标题；当表格作为 `DataFormModel.subGrids` 中的表单子表时或多表Tab布局时为必填。 |
| `description` | `string?`，默认 `null` | 表格描述，用于补充标题或业务用途说明。 |
| `ctrlId` | `string`，必填 | 表格控件唯一标识。后端模型使用 `required`，前端配置必须传入。 |
| `table` | `string`，必填 | 表格数据来源表名。后端模型使用 `required`，前端配置必须传入。 |
| `columns` | `string`，默认 `"*"` | 需要显示或处理的列，多个列以逗号分隔；`"*"` 表示按默认列集处理。 |
| `filters` | `MvcFilters?`，默认 `null` | 数据过滤条件。表单内 `isSubGrid = true` 且未提供过滤器时，按元数据关联列自动补充“子表关联列 = 主表 fid”；显式传入时使用该过滤器，不再自动补充关联条件。具体结构见 [jqGrid `filters` 过滤条件说明](jqgrid-filter.md)。 |
| `multiSelection` | `bool`，默认 `false` | 是否允许多选。 |
| `showSearchBar` | `bool`，默认 `false` | 是否显示搜索栏。 |
| `showPager` | `bool?`，默认 `null` | 是否显示分页栏；未设置时由控件默认行为决定。 |
| `shrink` | `bool?`，默认 `null` | 对应 jqGrid `shrinkToFit`，控制列宽是否随表格宽度按比例调整；不负责绑定容器或 Tab 切换的宽度事件。 |
| `rows` | `int`，默认 `10` | 每页行数。 |
| `reportGridUid` | `string?`，默认 `null` | `apppagegrid` 的报表配置 UID；存在时会从对应报表设置的 `datasql` 取数。 |
| `operationButtons` | `OperationButtons`，默认 `None` | 操作按钮配置，支持位运算组合，详见本文 [OperationButtons](#42-operationbuttons)。 |
| `rowEdit` | `bool`，默认 `false` | 编辑方式：`true` 为点击行进入行内编辑；`false` 为弹窗编辑。 |
| `saveModel` | `RowSaveModel?`，默认 `null` | 行内编辑的保存方式：`Client` 在客户端暂存，作为表单子表时与主表一起提交；`Server` 将行修改提交服务端。`rowEdit = true` 时传递给控件；未指定时，当前行内编辑默认使用 `Server`。 |
| `isSubGrid` | `bool?`，默认 `null` | 是否为表单子表模式；单表模式无需设置。 |
| `hasOperCol` | `bool?`，默认 `null` | 是否包含操作列。 |
| `defaultData` | `Dictionary<string, string>?`，默认 `null` | 新增记录时的默认字段值，值为字符串；与主表 `defaultData` 的对象类型不同。 |
| `initRowDatas` | `List<JsonElement>?`，默认 `null` | 初始行对象数组，在 `rowEdit = true` 的行内编辑模式下使用。当前实现不再检查 `gridStatus`，详见 [3.4 初始行数据](#34-初始行数据-initrowdatas)。 |
| `readonlyCols` | `IList<string>`，默认 `[]` | 按查看模式呈现、不能编辑的列。 |
| `disabledCols` | `IList<string>`，默认 `[]` | 编辑状态下以 Disabled 方式处理的列。 |
| `editableCols` | `IList<string>`，默认 `[]` | 可编辑列。 |
| `hiddenCols` | `IList<string>`，默认 `[]` | 隐藏列。 |
| `requiredCols` | `IList<string>`，默认 `[]` | 必填列。 |
| `showableCols` | `IList<string>`，默认 `[]` | 可见列。 |
| `orderbyAsc` | `string?`，默认 `null` | 升序排序列，多个列以逗号分隔。 |
| `orderBy` | `string?`，默认 `null` | 混合排序表达式，多个列以逗号分隔；格式为 `列名 asc/desc`，如 `"Name asc,Age desc"`。 |
| `orderbyDesc` | `string?`，默认 `null` | 降序排序列，多个列以逗号分隔。 |
| `showSummaryFooter` | `bool`，默认 `false` | 是否在 Footer 显示全表聚合统计。 |
| `grouping` | `GroupingOptions?`，默认 `null` | 行分组配置。非 `null` 时后端将其转换为 jqGrid 的 `grouping: true` 与 `groupingView`；详见 [3.5 分组设置](#35-分组设置-grouping)。 |

### 3.4 初始行数据 `initRowDatas`

`initRowDatas` 用于预置多条表格行。当前转换代码会传递非空数组，模板在 `rowEdit = true` 时使用；不会检查表单是否为新增状态。模型中的旧注释仍提及 `GridStatus`，但当前 `DataGridModel` 已没有该属性。

新增主表的子表通常同时设置 `saveModel = "Client"`，将初始行留在客户端并随主表提交。不要在会反复加载既有数据的表格上重复配置同一批初始行。

每一项都是一个行对象，属性名使用表格列名。例如，下面配置会创建两条初始明细：

```jsonc
{
  "ctrlId": "gridTestSub",
  "table": "FapTestDemoChild",
  "rowEdit": true,
  "saveModel": "Client",
  "initRowDatas": [
    { "Quality": 30, "Remark": "第一条初始数据" },
    { "Quality": 40, "Remark": "第二条初始数据" }
  ]
}
```

`initRowDatas` 的后端类型为 `List<JsonElement>`，因此每行可保留数值、布尔值、数组和嵌套对象等 JSON 类型，不应将整行预先序列化为 JSON 字符串。

使用 jQuery `.load(url, data)` 等表单方式提交 `DataFormModel` 时，jQuery 会将数组对象扁平化为类似下面的 `application/x-www-form-urlencoded` 键：

```text
subGrids[0][initRowDatas][0][Quality]=30
subGrids[0][initRowDatas][1][Quality]=40
```

`InitRowDatas` 已配置专用模型绑定器，可将上述扁平化键还原为行对象集合；也支持直接将完整 JSON 数组作为该字段的值。若接口使用 `application/json` 提交，则按普通 JSON 数组传递即可。

### 3.5 分组设置 `grouping`

`grouping` 对应后端的 `GroupingOptions`。当该属性不为 `null` 时，`DataGridModel` 转换为表格控件模型时会传递为 `GroupingOptions`，jqGrid 初始化时会启用 `grouping: true` 并使用该对象作为 `groupingView`。

使用分组至少应提供非空的 `groupField`。分组字段必须是 jqGrid `colModel.name` 中实际存在的字段名，并与实际列名保持完全一致（包括大小写）。多级分组时，下列数组按相同索引一一对应，建议长度与 `groupField` 保持一致。

| 字段 | 类型/默认值 | 说明 |
| --- | --- | --- |
| `groupField` | `string[]`，默认 `[]` | 分组字段数组。第一个元素为一级分组字段，后续元素依次为二级、三级分组字段。为空时 jqGrid 不启用分组。 |
| `groupColumnShow` | `bool[]`，默认 `[true]` | 是否显示对应分组字段所在的数据列。`false` 时仍按该字段分组，但隐藏原始数据列。 |
| `groupText` | `string[]`，默认 `["<b style='display: inline-block;width: 130px;'>{0}</b>"]` | 分组标题模板；`{0}` 会替换为分组值。模板可包含 HTML，因此只能由可信的页面配置提供，不能拼接未转义的用户输入。 |
| `groupOrder` | `string[]`，默认 `["asc"]` | 各分组层级的排序方向；使用 `"asc"` 或 `"desc"`。 |
| `groupSummary` | `bool[]`，默认 `[true]` | 是否显示对应分组的汇总区域。列本身还需要配置 jqGrid 的 `summaryType` 等聚合规则；本字段只控制分组汇总的显示。 |
| `groupSummaryPos` | `string[]?`，默认 `null` | 分组汇总显示位置；可使用 `"header"` 或 `"footer"`。未传入对应项时 jqGrid 默认使用 `"footer"`。 |
| `groupCollapse` | `bool`，默认 `false` | 初始加载时是否折叠各分组。`true` 时用户可再通过分组标题展开。 |

示例：按 `productCategory` 分组，保留分组列并在每个分组底部显示汇总。

```jsonc
"grouping": {
  "groupField": ["productCategory"],
  "groupColumnShow": [true],
  "groupText": ["<b>{0}</b>"],
  "groupOrder": ["asc"],
  "groupSummary": [true],
  "groupSummaryPos": ["footer"],
  "groupCollapse": false
}
```

多级分组示例：

```jsonc
"grouping": {
  "groupField": ["departmentName", "employeeType"],
  "groupColumnShow": [false, true],
  "groupText": ["部门：{0}", "人员类型：{0}"],
  "groupOrder": ["asc", "desc"],
  "groupSummary": [true, false],
  "groupSummaryPos": ["footer", "footer"],
  "groupCollapse": true
}
```

### 3.6 DataGridModel JSON 示例

```jsonc
{
  "title": "合同明细", // 表格标题
  "description": "合同产品明细列表", // 表格描述
  "ctrlId": "gridContractItems", // 表格控件ID
  "table": "AppContractItem", // 表格对应的数据表
  "columns": "ProductName,Spec,Qty,Price,TotalAmount", // 需要处理的列
  "filters": null, // 过滤条件
  "multiSelection": false, // 是否允许多选
  "showSearchBar": false, // 是否显示搜索栏
  "showPager": true, // 是否显示分页栏
  "shrink": true, // 列宽随表格宽度按比例调整
  "rows": 10, // 每页显示行数
  "reportGridUid": null, // 报表配置UID
  "operationButtons": 285, // CRUD = Search + Add + Edit + Delete + View
  "rowEdit": true, // true=行内编辑，false=弹窗编辑
  "saveModel": "Server", // 行保存方式：Client=客户端暂存，Server=服务端保存
  "isSubGrid": true, // 表单子表模式；单表模式无需设置
  "hasOperCol": true, // 是否包含操作列
  "defaultData": {
    "Qty": "1",
    "Price": "0",
    "TotalAmount": "0"
  },
  "initRowDatas": null, // rowEdit=true 时传入初始行对象数组，通常配合 saveModel="Client"
  "readonlyCols": [],
  "disabledCols": [],
  "editableCols": ["ProductName", "Spec", "Qty", "Price", "TotalAmount"],
  "hiddenCols": [],
  "requiredCols": ["ProductName", "Qty"],
  "showableCols": ["ProductName", "Spec", "Qty", "Price", "TotalAmount"],
  "orderbyAsc": null,
  "orderBy": "ProductName asc",
  "orderbyDesc": null,
  "showSummaryFooter": true,
  "grouping": {
    "groupField": ["ProductName"],
    "groupColumnShow": [true],
    "groupText": ["<b>{0}</b>"],
    "groupOrder": ["asc"],
    "groupSummary": [true],
    "groupSummaryPos": ["footer"],
    "groupCollapse": false
  }
}
```

### 3.7 DataGridModel 使用建议

- `ctrlId` 与 `table` 是后端必填属性；作为 `subGrids` 项时还应提供 `title`。
- 如果表格作为主表子表使用，设置 `isSubGrid = true`；不传 `filters` 时按元数据关联列和主表 `fid` 生成过滤器。传入自定义 `filters` 时，应自行包含所需的主子表关联条件。
- 如果需要主表内直接编辑子表明细，设置 `rowEdit = true`；新增主表的子表通常使用 `saveModel = "Client"`，编辑既有主表的子表通常使用 `saveModel = "Server"`。
- 若要预置多条新增明细，配合 `rowEdit = true`、`saveModel = "Client"` 和 `initRowDatas` 使用；单行默认值仍使用 `defaultData`。
- 希望列宽随表格宽度按比例调整时，可设置 `shrink = true`；容器宽度重算仍由 jqGrid 控件的自适应事件负责。
- 如果是后台管理类表格，可优先考虑 `operationButtons = 285` 或 `8477`。
- 如果只是展示列表，可将 `operationButtons = 0`。
- 如果需要汇总金额、数量等数据，可设置 `showSummaryFooter = true`。
- 如果需要按一个或多个列折叠展示数据，设置 `grouping`；`groupField` 必须对应表格实际字段名，且分组汇总还需要为参与汇总的列配置 `summaryType`。

## 4. 枚举说明

### 4.1 FormStatus

`DataFormModel.formStatus` 使用 `FormStatus`，推荐传枚举字符串。当前 `DataGridModel` 不含 `gridStatus`；表格行保存方式由 `saveModel` 指定。

可选值如下：

- `Add = 1`：新增
- `Edit = 2`：编辑
- `View = 3`：查看

说明：
- 项目 MVC JSON 配置已注册 `JsonStringEnumConverter`，支持枚举字符串；使用其他独立序列化配置时需另行确认。
- `DataFormModel.formStatus` 未设置时的 CLR 默认值为 `0`，并非 `View`，应显式传入合法状态。

### 4.2 OperationButtons

`operationButtons` 对应 `OperationButtons` 枚举，是一个带 `[Flags]` 的位运算枚举。

这意味着：
- 可以只传一个值，例如 `4` 表示 `Add`。
- 也可以把多个按钮按位组合后传数字，例如 `29` 表示 `Search + Add + Edit + Delete`。
- 项目已启用枚举字符串序列化，可使用 `"CRUD"` 等枚举名称或 `"Add, Edit, Delete"` 等组合字符串；本文保留数字示例便于计算按钮组合。

基础枚举值如下：

- `0` = `None`：无
- `1` = `Search`：查询
- `2` = `Refresh`：刷新
- `4` = `Add`：新增
- `8` = `Edit`：修改
- `16` = `Delete`：删除
- `32` = `ExportExcel`：导出 Excel
- `64` = `Import`：导入
- `128` = `BatchEdit`：批量编辑
- `256` = `View`：查看
- `512` = `ExportWord`：导出 Word
- `1024` = `TrackHistory`：追溯历史
- `2048` = `Chart`：图表
- `4096` = `SimpleSearch`：简单查询
- `8192` = `Copy`：复制
- `16384` = `File`：导出附件

组合枚举值如下：

- `136` = `OnlyEdit` = `Edit | BatchEdit`
- `285` = `CRUD` = `Add | View | Edit | Delete | Search`
- `8477` = `CRUDC` = `CRUD | Copy`
- `608` = `ImpExp` = `ExportExcel | Import | ExportWord`
- `8573` = `CRUDEXCEL` = `CRUDC | Import | ExportExcel`
- `28669` = `All` = `CRUDC | TrackHistory | BatchEdit | ImpExp | File | Chart`（该组合不包含 `Refresh`、`SimpleSearch`）

前端理解方式：
- 如果 `operationButtons = 0`，表示不显示任何操作按钮。
- 如果 `operationButtons = 4`，通常表示只显示“新增”。
- 如果 `operationButtons = 285`，通常表示显示增删改查。
- 如果 `operationButtons = 8477`，通常表示显示增删改查加复制。

### 4.3 RowSaveModel

`DataGridModel.saveModel` 使用该枚举，与主表的 `formStatus` 分开配置：

| 值 | 数值 | 行为 |
| --- | --- | --- |
| `Server` | `0` | 行修改提交服务端；当前行内编辑在 `saveModel = null` 时也使用此模式。 |
| `Client` | `1` | 行修改暂存在客户端；控件使用本地数据源，作为表单子表时随主表一起提交。 |

显式传入 `subGrids` 的表格通过 `saveModel` 控制保存方式；不要依赖主表 `formStatus` 自动推导。通过 `hasSubTable = true` 自动生成的子表则由系统根据主表状态设置：`Add` 使用 `Client`，`Edit` 使用 `Server`。

当前 `DataGridModel` 已移除 `gridStatus`，旧配置应改传 `saveModel`，并继续用主表的 `formStatus` 控制表单新增、编辑或查看。

## 5. 常用 OperationButtons 组合速查

下面给出几个前端联调中常见的 `operationButtons` 组合，可直接作为参考：

- `0` = `None`
  - 不显示任何操作按钮。
  - 适合纯展示型表格或子表。

- `4` = `Add`
  - 只显示新增按钮。
  - 适合只允许补录明细、不允许修改历史数据的场景。

- `8` = `Edit`
  - 只显示编辑按钮。
  - 适合不允许新增删除，只允许修订现有记录的场景。

- `16` = `Delete`
  - 只显示删除按钮。
  - 一般较少单独使用。

- `12` = `Add | Edit`
  - 显示新增和编辑。
  - 适合普通可维护表格，但不允许删除。

- `28` = `Add | Edit | Delete`
  - 显示新增、编辑、删除。
  - 适合典型的可维护明细表。

- `29` = `Search | Add | Edit | Delete`
  - 显示查询、新增、编辑、删除。
  - 适合需要查询入口但不需要查看按钮的表格。

- `285` = `CRUD`
  - 显示新增、查看、编辑、删除、查询。
  - 适合标准业务列表。

- `8477` = `CRUDC`
  - 显示增删改查 + 复制。
  - 适合需要快速复制记录的业务表格。

- `608` = `ImpExp`
  - 显示导入、导出 Excel、导出 Word。
  - 适合数据交换类表格。

- `8573` = `CRUDEXCEL`
  - 显示增删改查 + 复制 + Excel 导入导出。
  - 适合后台管理类表格。

- `28669` = `All`
  - 显示 `All` 枚举组合的按钮，不包含刷新与简单查询。
  - 适合管理员或调试场景，不建议普通业务页面默认使用。

## 6. 前端使用建议

- 推荐前后端统一采用驼峰命名 JSON。
- 推荐 `formStatus` 与 `saveModel` 使用枚举字符串，例如 `"Add"`、`"Client"`。
- `operationButtons` 当前更推荐传数字值，因为它是按位组合枚举。
- 如果需要组合多个操作按钮，请使用枚举值相加后的结果。
- 如果页面只是查看态，可将 `formStatus` 设置为 `View`。
- 如果子表需要和主表一起保存，可设置 `isSubGrid = true`。
- 如果子表需要在主表内直接编辑，建议设置 `rowEdit = true`。
- 如果是独立表格，可把 `DataGridModel` 单独作为页面配置模型理解和使用。

## 7. 可直接给接口使用的纯 JSON 提示

如果需要把示例直接提交给接口：

- 删除所有 `//` 注释。
- 当前项目已启用枚举字符串序列化；独立接口若使用其他配置，需确认其接受的格式。
- 如需传数值，`formStatus` 为 `Add=1` / `Edit=2` / `View=3`，`saveModel` 为 `Server=0` / `Client=1`，两者不要混用。
- `operationButtons` 如果使用组合按钮，建议直接传组合后的数字值。

## 8. 总结

`DataFormModel` 负责描述主表单，`DataGridModel` 负责描述表格配置。前端通常通过这两个模型控制：

- 页面展示哪些字段。
- 哪些字段可编辑、必填、隐藏。
- 表单当前是新增、编辑还是查看。
- 表格显示哪些工具栏按钮。
- 一个主表下挂多少个子表，以及子表如何编辑和展示。
- 独立表格如何分页、搜索、编辑、汇总、分组和排序。

在接口联调中，推荐优先使用本文档中的 JSON 模板作为起点，根据实际业务表名、列名和字段控制规则进行调整。

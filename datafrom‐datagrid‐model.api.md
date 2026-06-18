# DataFormModel 与 DataGridModel 前端 JSON 使用说明

本文档用于说明 `DataFormModel` 与 `DataGridModel` 在前端交互中的 JSON 结构、字段含义和示例写法，便于接口联调与页面配置。

## 1. 适用模型

- `src/Eis.AspNetCore/ViewModel/DataFormModel.cs:10`
- `src/Eis.AspNetCore/ViewModel/DataGridModel.cs:10`
- `src/Eis.AspNetCore/Controls/DataForm/DataFormOptions.cs:53`
- `src/Eis.AspNetCore/Controls/JqGrid/Enums/OperationButtons.cs:12`

其中：
- `DataFormModel`：用于描述主表单。
- `DataGridModel`：用于描述子表格配置。
- `FormStatus`：表单状态枚举，常用值为 `Add`、`Edit`、`View`。
- `OperationButtons`：子表工具栏/操作按钮枚举，支持位运算组合。

## 2. 使用说明

### 2.1 DataFormModel

`DataFormModel` 用于前端表单初始化、回显、编辑控制、字段显示控制，以及子表 `subGrids` 的组织。

常见用途：
- 页面首次加载时初始化表单。
- 根据状态切换新增、编辑、查看模式。
- 指定哪些字段只读、必填、隐藏、可编辑。
- 组织一个主表对应多个子表的展示结构。

### 2.2 DataGridModel

`DataGridModel` 通常作为 `DataFormModel.subGrids` 的元素存在，用于描述子表格。

常见用途：
- 配置子表对应的数据表。
- 控制子表是否允许行编辑。
- 控制子表列显示、必填、默认值、汇总页脚等行为。
- 配置子表工具栏展示哪些操作按钮。

## 3. 枚举说明

### 3.1 FormStatus

`formStatus` 和 `gridStatus` 推荐使用枚举字符串，便于前后端联调时直接理解含义。

可选值如下：

- `Add`：新增
- `Edit`：编辑
- `View`：查看

说明：
- 如果接口当前返回的是数字，例如 `1`、`2`、`3`，表示后端仍按枚举数值序列化。
- 如果希望前端直接看到 `Edit` 这类字符串，需要后端启用枚举字符串序列化。

### 3.2 OperationButtons

`operationButtons` 对应 `OperationButtons` 枚举，是一个带 `[Flags]` 的位运算枚举。

这意味着：
- 可以只传一个值，例如 `4` 表示 `Add`。
- 也可以把多个按钮按位组合后传数字，例如 `29` 表示 `Search + Add + Edit + Delete`。
- 如果后端启用了枚举字符串序列化，组合值也可能以字符串形式返回，例如 `"Add, Edit, Delete"`，但当前项目更常见的是传数字值。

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
- `28621` = `All` = `CRUDC | TrackHistory | BatchEdit | ImpExp | File | Chart`

前端理解方式：
- 如果 `operationButtons = 0`，表示不显示任何操作按钮。
- 如果 `operationButtons = 4`，通常表示只显示“新增”。
- 如果 `operationButtons = 285`，通常表示显示增删改查。
- 如果 `operationButtons = 8477`，通常表示显示增删改查加复制。

## 4. DataFormModel JSON 示例

> 注意：下面示例为前端阅读友好的 JSONC 风格，带中文注释。若直接给接口使用，请删除注释。

```jsonc
{
  "ctrlId": "frmContract", // 表单控件ID，前端用于区分当前表单实例
  "formStatus": "Edit", // 表单状态：Add / Edit / View
  "fid": "8a7f3c1d9e6b4a2f", // 主表数据主键ID
  "tableName": "AppContract", // 主表表名
  "colNames": "ContractNo,ContractName,CustomerName,SignDate,Amount,Remark", // 需要处理的列，逗号分隔；默认可为 "*"
  "isDesensitization": true, // 是否脱敏
  "showGroups": true, // 是否显示分组
  "timePoint": null, // 历史时刻；如支持历史版本查看可传时间戳，否则为 null

  "readonlyCols": [
    "ContractNo" // 只读列
  ],

  "disabledCols": [
    "CustomerName" // 禁用列
  ],

  "editableCols": [
    "ContractName",
    "SignDate",
    "Amount",
    "Remark" // 可编辑列
  ],

  "hiddenCols": [
    "CreateTime",
    "CreateUser" // 隐藏列
  ],

  "requiredCols": [
    "ContractName",
    "CustomerName",
    "SignDate" // 必填列
  ],

  "showableCols": [
    "ContractNo",
    "ContractName",
    "CustomerName",
    "SignDate",
    "Amount",
    "Remark" // 可显示列
  ],

  "defaultData": {
    "SignDate": "2026-06-18", // 默认签订日期
    "Amount": "0", // 默认金额
    "Remark": "" // 默认备注
  },

  "hasSubTable": true, // 是否包含子表
  "isTab": true, // 子表是否按 Tab 页签展示

  "subGrids": [
    {
      "title": "合同明细", // 子表标题
      "description": "合同产品明细列表", // 子表描述
      "ctrlId": "gridContractItems", // 子表控件ID
      "table": "AppContractItem", // 子表数据表名
      "columns": "ProductName,Spec,Qty,Price,TotalAmount", // 子表列，逗号分隔
      "filters": null, // 过滤条件；没有可传 null
      "multiSelection": false, // 是否允许多选
      "showSearchBar": false, // 是否显示搜索栏
      "showPager": true, // 是否显示分页
      "rows": 10, // 每页显示行数
      "reportGridUid": null, // 报表配置UID，没有可传 null
      "operationButtons": 285, // 操作按钮：CRUD = Search + Add + Edit + Delete + View
      "rowEdit": true, // 是否行内编辑：true=行编辑，false=弹窗编辑
      "gridStatus": "Edit", // 子表状态：Add / Edit / View
      "isSubGrid": true, // 是否作为子表处理
      "hasOperCol": true, // 是否包含操作列（如编辑、删除按钮）

      "defaultData": {
        "Qty": "1", // 默认数量
        "Price": "0", // 默认单价
        "TotalAmount": "0" // 默认总金额
      },

      "readonlyCols": [],
      "disabledCols": [],
      "editableCols": [
        "ProductName",
        "Spec",
        "Qty",
        "Price",
        "TotalAmount" // 子表可编辑列
      ],
      "hiddenCols": [],
      "requiredCols": [
        "ProductName",
        "Qty" // 子表必填列
      ],
      "showableCols": [
        "ProductName",
        "Spec",
        "Qty",
        "Price",
        "TotalAmount" // 子表可显示列
      ],

      "orderbyAsc": null, // 升序排序列
      "orderBy": "ProductName asc", // 混合排序表达式
      "orderbyDesc": null, // 降序排序列
      "showSummaryFooter": true // 是否显示汇总页脚
    },
    {
      "title": "付款计划", // 第二个子表标题
      "description": "合同付款节点", // 第二个子表描述
      "ctrlId": "gridPayPlan", // 第二个子表控件ID
      "table": "AppContractPayPlan", // 第二个子表表名
      "columns": "PayDate,PayPercent,PayAmount,Remark", // 第二个子表列
      "filters": null,
      "multiSelection": false,
      "showSearchBar": false,
      "showPager": true,
      "rows": 5,
      "reportGridUid": null,
      "operationButtons": 8477, // 操作按钮：CRUDC = 增删改查 + 复制
      "rowEdit": false, // false 表示弹窗编辑
      "gridStatus": "Edit",
      "isSubGrid": true,
      "hasOperCol": true,

      "defaultData": {
        "PayPercent": "0", // 默认付款比例
        "PayAmount": "0" // 默认付款金额
      },

      "readonlyCols": [],
      "disabledCols": [],
      "editableCols": [
        "PayDate",
        "PayPercent",
        "PayAmount",
        "Remark"
      ],
      "hiddenCols": [],
      "requiredCols": [
        "PayDate",
        "PayAmount"
      ],
      "showableCols": [
        "PayDate",
        "PayPercent",
        "PayAmount",
        "Remark"
      ],

      "orderbyAsc": "PayDate", // 按付款日期升序
      "orderBy": null,
      "orderbyDesc": null,
      "showSummaryFooter": false // 不显示汇总页脚
    }
  ]
}
```

## 5. DataGridModel 字段说明

下面列出 `DataGridModel` 在前端中最常关注的字段：

- `title`：子表标题。
- `description`：子表描述。
- `ctrlId`：子表控件唯一标识。
- `table`：子表对应表名。
- `columns`：需要显示或处理的列，逗号分隔。
- `filters`：筛选条件。
- `multiSelection`：是否允许多选。
- `showSearchBar`：是否显示搜索栏。
- `showPager`：是否显示分页栏。
- `rows`：每页显示行数。
- `reportGridUid`：关联报表配置UID。
- `operationButtons`：操作按钮配置，推荐优先查本节中的枚举值说明。
- `rowEdit`：是否使用行内编辑。
- `gridStatus`：子表状态，推荐用 `Add` / `Edit` / `View`。
- `isSubGrid`：是否作为子表使用。
- `hasOperCol`：是否显示操作列。
- `defaultData`：新增行默认值。
- `readonlyCols`：只读列。
- `disabledCols`：禁用列。
- `editableCols`：可编辑列。
- `hiddenCols`：隐藏列。
- `requiredCols`：必填列。
- `showableCols`：可见列。
- `orderbyAsc`：升序排序列。
- `orderBy`：综合排序表达式。
- `orderbyDesc`：降序排序列。
- `showSummaryFooter`：是否显示底部汇总。


## 6. 常用 OperationButtons 组合速查

下面给出几个前端联调中常见的 `operationButtons` 组合，可直接作为参考：

- `0` = `None`
  - 不显示任何操作按钮。
  - 适合纯展示型子表。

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
  - 适合普通可维护子表，但不允许删除。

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

- `28621` = `All`
  - 显示全部按钮。
  - 适合管理员或调试场景，不建议普通业务页面默认使用。

### 6.1 子表推荐组合

按常见页面用途，推荐如下：

- 纯展示子表
  - `operationButtons = 0`

- 可行内编辑子表
  - `operationButtons = 28`
  - 常配合 `rowEdit = true`

- 可查看 + 编辑的业务子表
  - `operationButtons = 285`

- 带复制能力的业务子表
  - `operationButtons = 8477`

- 需要批量导入导出的表格
  - `operationButtons = 8573`

### 6.2 使用建议

- 如果是子表，优先根据是否需要“新增 / 编辑 / 删除”来决定组合。
- 如果是管理型列表页，可优先考虑 `285` 或 `8477`。
- 如果只想让用户维护明细，不需要查询入口，`28` 往往更简洁。
- 如果页面已经有单独的筛选区域，`Search` 按钮可以不放进 `operationButtons`。
- 如果是普通业务用户页面，不建议默认使用 `All`。
## 6. 前端使用建议

- 推荐前后端统一采用驼峰命名 JSON。
- 推荐 `formStatus` 与 `gridStatus` 使用字符串值而不是数字值。
- `operationButtons` 当前更推荐传数字值，因为它是按位组合枚举。
- 如果需要组合多个操作按钮，请使用枚举值相加后的结果。
- 联调阶段可优先传最小字段集，逐步增加控制字段。
- 如果页面只是查看态，可将 `formStatus` 设置为 `View`。
- 如果子表需要和主表一起保存，可设置 `isSubGrid = true`。
- 如果子表需要在主表内直接编辑，建议设置 `rowEdit = true`。

## 7. 可直接给接口使用的纯 JSON 提示

如果需要把示例直接提交给接口：

- 删除所有 `//` 注释。
- 确认后端支持枚举字符串序列化。
- 如果后端尚未启用枚举字符串序列化，则把 `"Edit"` 改成对应枚举数值。
- `operationButtons` 如果使用组合按钮，建议直接传组合后的数字值。

## 8. 总结

`DataFormModel` 负责描述主表单，`DataGridModel` 负责描述子表配置。前端通常通过这两个模型控制：

- 页面展示哪些字段。
- 哪些字段可编辑、必填、隐藏。
- 表单当前是新增、编辑还是查看。
- 子表显示哪些工具栏按钮。
- 一个主表下挂多少个子表，以及子表如何编辑和展示。

在接口联调中，推荐优先使用本文档中的 JSON 模板作为起点，根据实际业务表名、列名和字段控制规则进行调整。


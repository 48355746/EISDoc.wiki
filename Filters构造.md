# 前端JavaScript构造

```
$.groups=function(gop) {
    var filters = $.extend({
        groupOp: "AND",
        rules: [],
        groups: []
    }, { groupOp: gop });
    rule = function (field, op, data) {
        filters.rules.push({
            field: field,
            op: op,
            data: data
        });
        return this;
    };
    groups = function (groups) {
        filters.groups.push(groups);
        return this;
    };
    getFilters = function () {
        return filters;
    };
    return {
        rule: rule,
        groups: groups,
        getFilters: getFilters
    };
};
var cgroup = $.groups('OR')
    .rule('field1', 'eq', 4)
    .rule('field2', 'cn', 5).getFilters();
var filters=$.groups('AND')
    .rule('field3', 'eq', '2')
    .rule('field4', 'lt', 2)
    .groups(cgroup).getFilters();
JSON.stringify(filters);
//result
{
  "groupOp": "AND",
  "rules": [
    {
      "field": "field3",
      "op": "eq",
      "data": "2"
    },
    {
      "field": "field4",
      "op": "lt",
      "data": 2
    }
  ],
  "groups": [
    {
      "groupOp": "OR",
      "rules": [
        {
          "field": "field1",
          "op": "eq",
          "data": 4
        },
        {
          "field": "field2",
          "op": "cn",
          "data": 5
        }
      ],
      "groups": []
    }
  ]
}
```

# C#构造一个Filters 
```
//且
var filters=Filters.Builder()
var filters=Filters.Builder(LogicalOperator.AND)
//或
var filters=Filters.Builder(LogicalOperator.OR)
```
# 添加Rule
```
//empstatus='Current'
var filters=Filters.Builder().AddRule(nameof(Employee.EmpStatus), SqlOperator.Equal, "Current");
```
# 构造一个子查询
```
//select EmpUid from GemProjectParticipants where ProjUid=''
var subQuery=SubQuery.BuildSubQuery(nameof(GemProjectParticipants), nameof(GemProjectParticipants.EmpUid), Filters.Builder().AddRule(nameof(GemProjectParticipants.ProjUid),SqlOperator.Equal,""));
```
# 添加一个子查询Rule
```
//Fid in (select EmpUid from GemProjectParticipants where ProjUid='')
var filters=Filters.Builder().AddRule(nameof(Employee.Fid), SqlOperator.NotIn,subQuery);
```
# 添加多个Rule
```
//Fid in (select EmpUid from GemProjectParticipants where ProjUid='') and EmpStatus='Current'
var filters=Filters.Builder()
                .AddRule(nameof(Employee.Fid), SqlOperator.NotIn, SubQuery.BuildSubQuery(nameof(GemProjectParticipants), nameof(GemProjectParticipants.EmpUid), Filters.Builder().AddRule(nameof(GemProjectParticipants.ProjUid), SqlOperator.Equal, "")))
                .AddRule(nameof(Employee.EmpStatus), SqlOperator.Equal, "Current");
```

# 添加多层Rule
```
//BusinessUid='111' and TaskState='Completed' and (ExecutorEmpUid='22' or AgentEmpUid='22')
var filters= Filters.Builder()
                                        .AddRule(nameof(WfTask.BusinessUid), SqlOperator.Equal, "111")
                                        .AddRule(nameof(WfTask.TaskState), SqlOperator.Equal, "Completed")
                                        .AddFilters(Filters.Builder(LogicalOperator.OR).AddRule(nameof(WfTask.ExecutorEmpUid), SqlOperator.Equal, "22").AddRule(nameof(WfTask.AgentEmpUid), SqlOperator.Equal, "22"));
```
# C#
* Filters
```
    /// <summary>
    /// 过滤
    /// </summary>
    public class Filters
    {
        /// <summary>
        /// 组关系
        /// </summary>
        [JsonPropertyName("groupOp")]
        public LogicalOperator GroupOp { get; set; }
        /// <summary>
        /// 规则
        /// </summary>
        [JsonPropertyName("rules")]
        public List<FilterRule> Rules { get; set; } = new List<FilterRule>();
        /// <summary>
        /// filters 组
        /// </summary>
        [JsonPropertyName("groups")]
        public List<Filters> Groups { get; set; } = new List<Filters>();
        /// <summary>
        /// 构造filters
        /// </summary>
        /// <param name="logicalOperator"></param>
        /// <returns></returns>
        public static Filters Builder(LogicalOperator logicalOperator = LogicalOperator.AND)
        {
            return new Filters { GroupOp = logicalOperator };
        }
    }
    

```
* FilterRule
```
   public class FilterRule
   {
       /// <summary>
       /// field
       /// </summary>
       [JsonPropertyName("field")]
       public string Field { get; set; } = null!;
       /// <summary>
       /// 操作符
       /// </summary>
       [JsonPropertyName("op")]
       [JsonConverter(typeof(SqlOperatorJsonConverter))]
       public SqlOperator Op { get; set; }
       /// <summary>
       /// 值
       /// </summary>
       [JsonPropertyName("data")]
       public object? Data { get; set; }        
       /// <summary>
       /// 子查询
       /// </summary>
       [JsonPropertyName("query")]
       public SubQuery? SubQuery { get; set; }
       /// <summary>
       /// sql字段
       /// </summary>
       [JsonPropertyName("column")]
       public SqlField? SqlField { get; set; }
       /// <summary>
       /// 关联表条件数据
       /// </summary>
       [JsonPropertyName("joindata")]
       public JoinData? JoinData { get; set; }
   }
   /// <summary>
    /// 子查询
    /// </summary>
    public class SubQuery
    {
        /// <summary>
        /// 表名
        /// </summary>
        public string Tn { get; set; } = null!;
        /// <summary>
        /// 列名
        /// </summary>
        public string Cn { get; set; } = null!;
        /// <summary>
        /// 过滤
        /// </summary>
        public Filters? Filters { get; set; }       
    }
    /// <summary>
    /// 关联条件数据,序列化 不要建构造函数
    /// </summary>
    public class JoinData
    {
        /// <summary>
        /// 条件列
        /// </summary>
        [JsonPropertyName("field")]
        public string Field { get; set; } = null!;
        /// <summary>
        /// 条件数据
        /// </summary>
        [JsonPropertyName("data")]
        public object? Data { get; set; } = default!;
    }
```

# Json
```
 "filters":{
            "groupOp":"AND",
            "rules":[
                {
                    "field":"Fid",
                    "op":"in",
                    "query":{//子查询
                        "tn":"WfCc",
                        "cn":"BillUid",
                        "filters":{
                            "groupOp":"AND",
                            "rules":[
                                {
                                    "field":"BusinessUid",
                                    "op":"eq",
                                    "data":"3577655145439166464"
                                },
                                {
                                    "field":"EmpUid",
                                    "op":"eq",
                                    "data":"1015186658020036608"
                                }
                            ],
                            "groups":[

                            ]
                        }
                    }
                }
            ],
            "groups":[

            ]
        },
//关联条件：EntityName为参照字段，op为操作符，joindata描述引用表条件。sql：alias.TableCategory=@Pv,表最后会关联参照表。
var filters={ "groupOp": "AND", "rules": [{"field": "EntityName", "op": "eq", "joindata": { "field": "TableCategory", data: c },"data":"" }] };

```
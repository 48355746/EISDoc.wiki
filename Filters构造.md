# Filters查询过滤结构
```
{
    "groupOp": "AND",
    "rules": [
        {
            "field": "CurrDate",
            "op": "ge",
            "data": 1735660800
        },
        {
            "field": "CurrDate",
            "op": "le",
            "data": 1738339199
        },
        {
            "field": "EmpUid",
            "op": "in",
            "data": [
                "989776413466824708",
                "989776413466824710",
                "989776413471019009",
                "989776413471019011",
                "989776413471019013",
                "989776413475213313",
                "989776413475213315"
            ],
            "joinField": "DeptUid"
        }
    ],
    "groups": []
}
```
# 查询规则FilterRule
* 常规rule :field 字段名称，op 操作符，data：字段值。sql解析条件:where CurrDate >= 1735660800  
**field 如果带MC或下划线，则会生成关联规则。**     
**如果字段EmpUid为参照Employee表，EmpName为refName。则field设置成EmpUidMC，会将Employee.EmpName做条件字段。**   
**如果参照关联字段设置了EmpCode,当field设置为EmpUid_EmpCode时，会将Employee.EmpCode做条件字段。**  
```
//1、普通字段 
        {
            "field": "CurrDate",
            "op": "ge",
            "data": 1735660800
        } 
 sql:CurrData>=1735660800  
 //2、参照字段EmpUid,参照表Employee，参照字段EmpName。
        {
            "field": "EmpUid",
            "op": "eq",
            "data": '111'
        } 
sql:EmpUid='111';
        {
            "field": "EmpUidMC",
            "op": "eq",
            "data": '张三'
        } 
sql: left join Employee b on b.Fid=a.EmpUid where b.EmpName='张三'  
//3、参照字段关联列,field命名：参照字段名_关联列名。例如：EmpUid是参照字段，参照表Employee，EmpCode为参照表Emploee的字段。
        {
            "field": "EmpUid_EmpCode",
            "op": "eq",
            "data": '111'
        } 
sql:left join Employee b on b.Fid=a.EmpUid where b.EmpCode='111'  
```

* 数据库字段规则DbFileRule,sql解析条件:where EmpUid=DeptUid
```
        {
            "field": "EmpUid",
            "op": "eq",            
            "dbField": "DeptUid"
        }
```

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
# 子查询
```
    let subfilters1=$.groups('AND').rule('ProjBillCode', 'nn','').getFilters();
    let subfilters2=$.groups('AND').rule('ProjBillCode2', 'nn','').getFilters();
    let filters={ "groupOp": "AND", "rules": [{ "field": "ProjBillCode", "op": "eq", "data": projcode }, { "field": "ProjBillCode", "op": "ni", "query": {"tn":'SnkLbsConfirmPayment',"cn":'ProjBillCode',"filters":subfilters1}}
    , { "field": "ProjBillCode", "op": "ni", "query": {"tn":'SnkLbsConfirmPayment',"cn":'ProjBillCode2',"filters":subfilters2}}
    ] }; 
```
# 字段
```
//sql   where field1=field2

{ "groupOp": "AND", "rules": [{ "field": "field1", "op": "eq", "dbfield": "field2"}]}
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
        /// 数据库表字段
        /// </summary>
        [JsonPropertyName("dbfield")]
        public string? DbField { get; set; }
        /// <summary>
        /// 关联表字段
        /// </summary>
        [JsonPropertyName("joinfield")]
        public string? JoinField { get; set; }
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
                    "subQuery":{//子查询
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
# 构造一个Filters 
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
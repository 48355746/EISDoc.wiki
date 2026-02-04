# ajax get同步执行
```
$.getSync = function (url, data, callback) {
    $.ajaxSettings.async = false;
    $.get(url, data, callback);
    $.ajaxSettings.async = true;
}
```
# ajax post同步执行
```
$.postSync = function (url, data, callback) {
    $.ajaxSettings.async = false;
    $.post(url, data, callback);
    $.ajaxSettings.async = true;
}
```
# 删除数据接口
```
$.deleteData = function (keyName, keyValues, tn, callback){}
//参数：keyName键名称，keyValues键值array,tn表，callback 成功回调
```
# 保存数据
```
$.saveData= function (tn, oper, mainData, afterSaveCallback) {}
//参数：tn表名，oper操作符(add,edit,del),mainData主数据，afterSaveCallback 成功保存后的回调函数
//批量更新:oper:'batchEdit',mainData.fids=['','']，参照数据:colname:{refId:"111"},多语言:colname:{"currv":'',"zhcn":"","zhtw":'',"en":"","ja":''}
//demo
                                var entryEntity = { 'Fid': entryUid, 'DealStatus': 2 };
                                $.saveData('EmpEntryInfo', 'edit', entryEntity, function () {                                    
                                    $('#grid-waiting').refresh();
                                    dialog.modal("hide");
                                });

```
# 存在数据
```
 //存在数据,参数：tn表，filters条件，return boolean
    $.existData = function (tn, filters)
```
# 求个数
```
  /**
   * 求个数
   * @param {any} tn 表
   * @param {any} col 个数列
   * @param {any} filters 过滤条件
   * @returns
   */
$.dataCount = function (tn,col, filters) 
```
# 求和
```
    /**
     * 求和
     * @param {any} tn 表
     * @param {any} col 求和列
     * @param {any} filters 过滤条件
     * @returns
     */
    $.dataSum = function (tn, col, filters)
```
# 访问webapi的ajaxPost方法
```
//参数：async =false 为同步调用
$.ajaxPost = function (url, data, callback,async){}
```
# 查询数据
## 获取首条数据
```
/**
 * 获取首条数据，无则为undifined
 * @param {any} options
 * {
    "table": "FapTestDemo",
    "columns": "*",
    "exceptColumns": [],
    "orderbyAsc": "Id",
    "filters": {
        "groupOp": "AND",
        "rules": [
            { "field": "TextArea", "op": "nu", "data": "" },
            { "field": "IsTrue", "op": "eq", "data":false }
        ]
    }
}
 * @returns object firstData
 */
$.getData = function (options) {}
//demo
var price=$.getData({}).price;
```
## 查询数据
```
    /**
     * 查询数据
     * @param {any} options 查询参数
     * {
        "table": "FapTestDemo",
        "columns": "*",
        "exceptColumns": [],
        "orderbyAsc": "Id",
        "filters": {
            "groupOp": "AND",
            "rules": [
                { "field": "TextArea", "op": "nu", "data": "" },
                { "field": "IsTrue", "op": "eq", "data":false }
            ]
        }
    }
     * @param {any} callback 参数：数据列表 function(datalist){}
    * @param {bool} async 是否异步，默认true
     */
    $.queryData = function (options, callback,async) {};
//demo
$.queryData( {
        "table": "FapTestDemo",
        "columns": "*",
        "exceptColumns": [],
        "orderbyAsc": "Id",
        "filters": {
            "groupOp": "AND",
            "rules": [
                { "field": "TextArea", "op": "nu", "data": "" },
                { "field": "IsTrue", "op": "eq", "data":false }
            ]
        }
    },function(datalist){});
```
## 参数QueryOptions说明
```
{
        "table": "FapTestDemo",
        "columns": "*",
        "exceptColumns": [],
        "orderbyAsc": "Id",
        "filters": {
            "groupOp": "AND",
            "rules": [
                { "field": "TextArea", "op": "nu", "data": "" },
                { "field": "IsTrue", "op": "eq", "data":false }
            ]
        }
    }
```
1. table:表
1. columns：列
1. exceptColumns：排除列，可以不设置
1. orderbyAsc:升序列
1. filters:过滤设置
```
        "filters": {
            "groupOp": "AND",//条件逻辑符and，or
            "rules": [
                { "field": "TextArea", "op": "nu", "data": "" },
                { "field": "IsTrue", "op": "eq", "data":false }
            ]
        }
```
* rules参数说明
1. field:字段名称
1. op：操作符
1. data：数据

### op 操作符
```
   public enum SqlOperator
    {
        /// <summary>
        /// 等于=
        /// </summary>
        [Description("等于")]
        [SqlOperatorAlias("eq", "=")]
        Equal,
        /// <summary>
        ///不等于!= 
        /// </summary>
        [Description("不等于")]
        [SqlOperatorAlias("ne", "!=")]
        NotEqual,
        /// <summary>
        /// 小于
        /// </summary>
        [Description("小于")]
        [SqlOperatorAlias("lt", "<")]
        Less,
        /// <summary>
        /// 小于等于
        /// </summary>
        [Description("小于等于")]
        [SqlOperatorAlias("le", "<=")]
        LessOrEqual,
        /// <summary>
        /// 大于>
        /// </summary>
        [Description("大于")]
        [SqlOperatorAlias("gt", ">")]
        Greater,
        /// <summary>
        /// 大于等于>=
        /// </summary>
        [Description("大于等于")]
        [SqlOperatorAlias("ge", ">=")]
        GreaterOrEqual,
        /// <summary>
        /// 开始于 like n%
        /// </summary>
        [Description("开始于")]
        [SqlOperatorAlias("bw", "like")]
        BeginWith,
        /// <summary>
        /// 非开始于 not like n%
        /// </summary>
        [Description("非开始于")]
        [SqlOperatorAlias("bn", "not like")]
        NotBeginWith,
        /// <summary>
        /// 包含在 in
        /// </summary>
        [Description("包含在")]
        [SqlOperatorAlias("in", "in")]
        In,
        /// <summary>
        /// 非包含在 not in
        /// </summary>
        [Description("不包含在")]
        [SqlOperatorAlias("ni", "not in")]
        NotIn,
        /// <summary>
        /// 结束于 like %n
        /// </summary>
        [Description("结束于")]
        [SqlOperatorAlias("ew", "like")]
        EndWith,
        /// <summary>
        /// 非结束于 not like %n
        /// </summary>
        [Description("非结束于")]
        [SqlOperatorAlias("en", "not like")]
        NotEndWith,
        /// <summary>
        /// 包含 like %n%
        /// </summary>
        [Description("包含")]
        [SqlOperatorAlias("cn", "like")]
        Contains,
        /// <summary>
        /// 不包含 not like %n%
        /// </summary>
        [Description("不包含")]
        [SqlOperatorAlias("nc", "not like")]
        NotContain,
        /// <summary>
        /// 为空 is null
        /// </summary>
        [Description("为空")]
        [SqlOperatorAlias("nu", "is null")]
        Null,
        /// <summary>
        /// 不为空 is not null
        /// </summary>
        [Description("不为空")]
        [SqlOperatorAlias("nn", "is not null")]
        NotNull
    }
```
# 事件流调用
```
//eventUid 事件流FID，fids 数据uid 数组
$.workflow.executeEventflow(eventUid, fids);
```

# MetadataTable
* TableName	表名
* TableComment	名称
* TableType	类型（ 系统表，业务表）
* TraceAble	历史追溯,可追溯数据修改历史
* TableCategory	分类
* DataDeleteMode	数据删除方式（逻辑删除，物理删除）
* TableDesc	描述
* ProductUid	所属产品
* SortBy	排序
* IsSync	同步标识，已同步数据库生成物理表
# MetadataColumn
## 基本属性
* ColName	列名
* ColComment	列描述
* Placeholder	占位符
* CtrlType	控件选择
```
TEXT	文本框
PASSWORD	密码
DOUBLE	小数
MONEY	金额
INT	整数
DATETIME	日期时间
DATE	日期
TIME	时间
REFERENCE	参照
COMBOBOX	下拉框
MEMO	多行文本
FILE	附件
TAG	标签
IMAGE	图片
EMAIL	邮箱
CHECKBOX	勾选
CHECKBOXLIST	多选
RICHTEXTBOX	富文本
NATIVE	籍贯
STAR	标星
RANGE	范围
YearMonth	年月
Icon	图标
Latex	公式
Year	年
```
* ColType	存储类型
```
PK	主键
UID	UID
STRING	字符串
INT	整型
LONG	长整型
DOUBLE	浮点型
DATETIME	日期时间
DATE	日期
TIME	时间
BOOL	布尔型
CLOB	长文本
BLOB	字节
DECIMAL	金额
```
* ColOrder	排序
* ColLength	存储长度
* ColPrecision	精度 --数值需设置精度
* ColDefault	默认值
* DisplayWidth	显示长度
* EditAble	可编辑
* NullAble	可空
* ShowAble	可见
* MultiAble	可多选
* IsMultiLang	多语字段--根据支持得语言，会生成多个字段
* ColProperty	属性
```
PK	主键
Default	默认项
Extend	扩展项
Feature	特性项
```
* IsSecrecy	保密--字段内容加密
* ChineseAble	金额可大写--金额控件显示中文大写
* IsComputed	计算字段--仅做展示，不生产数据库字段
* CalculationExpr	计算表达式--设置计算字段得 计算表达式
* SortDirection	排序方向
* DisplayFormat	显示格式
* ColGroup	列分组 --列分组

## 参照属性

* RefType	参照类型
* RefTable	参照表
* RefID	参照FID列
* RefCode	参照编码列
* RefName	参照名称列
* RefCondition	参照条件
* RefCols	参照其他列
* RefReturnMapping	参照返回值映射

## 下拉属性
* ComboxSource	下拉数据源
## 数值属性
* MinValue	最小值
* MaxValue	最大值
## 附件属性
* FileSuffix	附件扩展名
* FileCount	附件个数
* FileSize	附件大小
## 校验属性
* RemoteChkURL	远程校验URL
* RemoteChkMsg	远程校验提醒
# 确认表单（确认的时候可能要展示表单信息）
* $.confirmFormDialog(title, dataFormModel, initCallback, okCallback) 
## 参数说明
* title窗口标题
* dataformModel显示数据参数
* initCallback初始化函数
* okCallback回调函数

### dataformModel参数说明
* ctrlId jqgrid id
* fid 操作记录id
* tableName 数据表名
* colNames 查询字段
* formStatus form操作状态(edit,view)
* ReadonlyCols 设置只读字段
* EditableCols 设置可编辑字段
* HiddenCols 设置隐藏字段
* RequiredCols 
* ShowableCols 设置可见字段
* DefaultData 
### 举例
`{ ctrlId: 'grid-handover', fid: fid, tableName: 'EmpResignHandover', colNames: "Id,Fid,Ts,Remark,FileContent,EmpUid,DeptUid,EmpCode,EntryDate,LeaveDate,FixedAssetsNum,FixedAssetsNum,WorkHandover,	Docoment,ResignedAssetsBeUsed,OtherOfDept,HandoverPersonDept,HandoverPersonDeptConfirm,LeaderDeptConfirm", formStatus: 'edit', readonlyCols: ["HandoverPersonDept", "WorkHandover", "Docoment", "ResignedAssetsBeUsed", "OtherOfDept", "HandoverPersonDept", "HandoverPersonDeptConfirm"], hiddenCols: ["LeaderDeptConfirm"] }`
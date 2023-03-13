# 常规窗口大小
```
$.dialog(title, url, buttons, data, callback,footer)
```
###  参数说明：
*  title窗口标题
*  url请求地址
* buttons 操作按钮
```
{
                edit: {
                    label: $.lang("edit", "编辑"),
                      className: "btn-primary btn-link",
                      callback: function () {
                          editGuid();
                      }
                 }
 }
```
* data 请求数据
* callback 初始化回调函数
* footer 操作按钮位置，true 底部，false 头部
# 较小
```
$.dialogSmall(title, url, buttons, data, callback,footer)
```
# 较大
```
$.dialogLarge(title, url, buttons, data, callback,footer)
```
# 全屏
```
$.dialogFullscreen(title, url, buttons, data, callback,footer)
```
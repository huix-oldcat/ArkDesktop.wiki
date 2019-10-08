使用方法：
配置文件的`<StaticPic xmlns="ArkDesktop">`下新建节点`<LuaScript></LuaScript>`和`<LuaType></LuaType>`，即可覆盖普通的序列帧动画。

# LuaType
- `Active`：期望脚本死循环，脚本结束执行后会重新执行脚本直至用户结束程序
- `Passive`：第一次调用`Main()`来拉起脚本执行，然后脚本执行Lua脚本生成的序列指令。指令结束后重新调用`Main()`

# 插件提供的接口

## Slepp

### Arguments
- `int` 你需要的睡眠时间，单位毫秒

### Return
void

## LoadBitmap

### Arguments
- `string` 基于`./Resources/ArkDesktop.StaticPic/`的相对路径，开头无需斜线
- `bool = true` 加载失败是否直接在宿主程序抛出异常。

### Return
- `int` 图片的ID，从0开始，仅在参数2为false时且加载失败时返回-1，否则可以默认返回值递增

## DisplayBitmap

### Arguments
- `int` 图片ID

### Return
- `bool` 是否成功，失败则是因为ID越界

## RequestClickEvent

### Arguments
- `string` 在用户点击本框时要调用的函数名称。传入空字符串来取消点击事件。

### Return
void
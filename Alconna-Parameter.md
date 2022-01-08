## 正则匹配

`Alconna` 提供了一些预制的正则表达式, 通常以 "Any" 打头

您可以在`alconna.types`里找到它们:
- AnyStr: 任意字符
- AnyDigit: 任意整数
- AnyFloat: 任意浮点数
- AnyIP: 任意ip
- AnyUrl: 任意链接
- Bool: `"True"`或`"False"`

当然，您可以填入自己的正则表达式

!!!warning
> 请尽量不要在`option`与`subcommand`的`name`里填入正则表达式


## Args

`Args` 是一个特殊的类，用来包装`command`中的`args`
```python
opt = Option("test", args=Args(foo=AnyStr, num=AnyDigit).default(foo="bar"))
```
或
```python
opt = Option("test", args=Args["foo":str:"bar", "num":int])
```

注: 在Args中, `AnyStr`与`str`是等价的, 其他类型同理

`Args` 构造时需要格式为key-value的多个参数, 或传入多个slice对象

推荐使用Args相关的魔术方法，如
```python
>>> ar = Args["test":bool:"True"]["aaa":str:"bbb"] << Args["perm":AnyStr:"de"] + ["month", AnyDigit]
>>> ar["foo"] = ["bar", ...]
>>> ar
Args('test': '(True|False)' = 'True', 'aaa': '(.+)' = 'bbb', 'perm': '(.+)' = 'de', 'month': '(\d+)', 'foo': 'bar' = '<class 'inspect._empty'>')
>>> ar["foo"]
('bar', <class 'inspect._empty'>)
```

`Args.default()` 用来设置`key`对应的`value`的默认值，可以传入`alconna.types`下的`Empty` (实际为inspect._empty)

对于`int`,`bool`类的参数, `Alconna`解析成功后会把匹配出来的值(应该是str) 转回对应的类型 (如`'123'`变为`123`)

## AnyParam 与 AllParam

`AnyParam`与`AllParam`是特殊的两种参数类型, 作用分别为**单参**泛匹配与**全参**泛匹配

您可以在`alconna.types`里找到它们

对于同个命令, `/test foo bar 123`来讲

```python
test1 = Alconna(
        command="/test",
        main_args=Args["wild":AnyParam],
    )
test2 = Alconna(
        command="/test",
        main_args=Args["wild":AllParam],
    )
```

`test1`只能将`foo`匹配给`wild`

而 `test2` 能够将`foo bar 123` 匹配给`wild`

!!!warning
> `AllParam`会直接截断后续的命令解析操作, 请谨慎使用

## Option

`Option` 是基础的选项类
```python
option = Option("name", key1=value1, key2=value2)
```
或
```python
option = Option("name", args=Args(key1=value1, key2=value2))
```

`Option` 需要两类参数
- name: 该 `Option`的名字，必填
- args: 该 `Option`可能的参数，选填，可用kwargs形式或`Args`

当只填写了`name`时，`Alconna`会默认该`Option`的参数为 Ellipsis (即"...")

`args`的格式为key-value, `key`是作为该参数的说明与查找的，在指令中不需要输入; `value`支持一般字符串、正则表达式与元素类型

### Alias
`Option` 可以传入alias参数，作为该option的选项别名

构造`Option`时, 以下两种方式是可用的:
```python
Option("--time", alias="-t", args=Args["sec":int])
```
与
```python
Option("--time| -t", args=Args["sec":int])
```
解析时, `--time 30` 与 `-t 30`都将被成功解析

### Action
`Option` 可以传入一个`Action`, 这个Action应该是Callable的`function`

`Action` 可以传入的参数的个数应该与`Option`的`Args`给出的参数个数一致
```python
Option("--foo", Args["bar":int], action=lambda x: 2*x)  # 合法
Option("--foo", Args["bar":str, "bar1":bool], action=lambda x: x.strip())  # 非法
```

## Subcommand

`Subcommand` 比起 `Option` 更类似于一个单独的`Command`, 当然, 没有命令头
```python
subcommand = Subcommand("name", Option("option1"), Option("option2"), key1=value1, key2=value2)
```
或
```python
subcommand = Subcommand("name", Option("option1"), Option("option2"), args=Args(key1=value1, key2=value2))
```

`Subcommand` 需要三类参数
- name: 该 `Option`的名字，必填
- options: 该`Subcommand`可能的选项，选填，可选多个
- args: 该 `Option`可能的参数，选填，可用kwargs形式或`Args`

当只填写了`name`时，`Alconna`会默认该`Subcommand`的参数为 Ellipsis (即"...")

`options` 为选项类的列表, 但注意不能嵌套`Subcommand`

`args`的格式为key-value, `key`是作为该参数的说明与查找的，在指令中不需要输入; `value`支持一般字符串、正则表达式与元素类型



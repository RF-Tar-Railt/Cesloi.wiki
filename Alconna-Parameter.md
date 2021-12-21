## 正则匹配

`Alconna` 提供了一些预制的正则表达式, 通常以 "Any" 打头
- AnyStr: 任意字符
- AnyDigit: 任意数字
- AnyIP: 任意ip
- AnyUrl: 任意链接
- Bool: `"True"`或`"False"`

当然，您可以填入自己的正则表达式

!!!warning
> 请尽量不要在`option`与`subcommand`的`name`里填入正则表达式

## Pattern
`Pattern` 是一个实验性的类，存放了上述的正则匹配表达式

使用时输入
```python
Pattern.string | Pattern.boolean
```
或
```python
Pattern(str) | Pattern.compile(int) | Pattern[bool]
```

## Args

`Args` 是一个特殊的类，用来包装`command`中的`args`
```python
opt = Option("test", args=Args(foo=AnyStr, num=AnyDigit).default(foo="bar"))
```
或
```python
opt = Option("test", args=Args["foo":AnyStr:"bar", "num":AnyDigit])
```

`Args` 构造时需要格式为key-value的多个参数, 或传入多个slice对象

推荐使用Args相关的魔术方法，如
```python
>>> ar = Args["test":Bool:"True"]["aaa":Pattern(str):"bbb"] << Args["perm":AnyStr:"de"] + ["month", AnyDigit]
>>> ar["foo"] = ["bar", Pattern[...]]
>>> ar
Args('test': '(True|False)' = 'True', 'aaa': '(.+)' = 'bbb', 'perm': '(.+)' = 'de', 'month': '(\d+)', 'foo': 'bar' = '<class 'inspect._empty'>')
>>> ar["foo"]
('bar', <class 'inspect._empty'>)
```

`Args.default()` 用来设置`key`对应的`value`的默认值，可以传入`alconna.types`下的`Empty` (实际为inspect._empty)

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



## 奇奇怪怪的命令
`Alconna` 的 `command`支持写入正则表达式, 所以以下命令是可以的

```python
>>> w = Alconna(command=f"查询{AnyStr}天气")
>>> d = Alconna(headers=["."], command=f"d{AnyDigit}")
>>> w.analyse_message("查询北京天气").header
'北京'
>>> d.analyse_message(".d100").header
'100'
```
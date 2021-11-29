## Alconna 是什么?

[`Alconna`](https://github.com/RF-Tar-Railt/Cesloi-Alconna) 是 `Arclet` 下的命令解析器, 现属于 `Cesloi`

`Alconna` 提供了简单的构造方法, 无需调整过多参数便可使用; 可以解析字符串与消息链

`Alconna` 会将解析的结果包装成 `Arpamar`, 你可以通过 `Arpamar` 获取传入的消息内容

```python
>>> from alconna import *
>>> v = Alconna(headers=[""], command="img", options=[
    Subcommand("download", Option("-p", path=AnyStr)), 
    Subcommand("upload", Option("-u", url=AnyUrl), Option("-f", file=AnyStr))])
>>> result = v.analysis_message("img upload -u http://www.baidu.com")
>>> result.get("upload").get("-u").get("url")
'http://www.baidu.com'
```

## 前身

`Alconna` 的前身是 [`Cesloi-CommandAnalysis`](https://github.com/RF-Tar-Railt/Cesloi-CommandAnalisys)

相比 `Alconna`, `CommandAnalysis` 结构更加简单, 但遗憾的是只能解析字符串命令

```python
>>> from command import *
# 与上面Alconna的对比
>>> v = Command(headers=[""], main=["img", [["download", ["-p", AnyStr]], ["upload", [["-u", AnyStr], ["-f", AnyStr]]]]])
>>> v.analysis("img upload -u http://www.baidu.com")
'http://www.baidu.com'
>>> v.analysis("img upload -f img.png")
'img.png'
```

## 命令的结构

我们假设一条命令为
```
sdist upload -r pypi
```

当我们以json结构去表示这个命令时, 有大致两种结构:

`"_upload_"`, 下划线表示该处为`single-str-match`, 即参数只能为指定字符串

`"%pypi%"`, 百分号表示该处为`any-str-match`, 即参数可以为任意字符串

```json5
a = {
    "main":
    {
        "name": ["sdist"],
        "separate": " ",
        "args": " _upload_ "
    },
    "separate": " ",
    "subcommand":
    {
        "name": ["-r"],
        "separate": " ",
        "args": " %pypi% "   
    }
}

b = {
    "name": ["sdist"],
    "separate": " ",
    "args":
    {
        "name": ["upload"],
        "separate": " ",
        "args":
        {
            "name": ["-r"],
            "separate": " ",
            "args": " %pypi% "
        }
    }
}
```

# NoneBot2 控制台回显示例

[English](README.md)

这个 NoneBot2 控制台插件会把 `/weather` 或 `/天气` 后面的文字原样发回来。

命令会连续回发两次输入的文字。没有输入时，机器人会提示填写地点。[命令源码](nonebot_plugin_minecraft_bedrock_server_notification/__init__.py)

## 从源码运行

1. 克隆本仓库。在 NoneBot2 项目的 Python 环境中运行 `python -m pip install nonebot-adapter-console`。
2. 把 `nonebot_plugin_minecraft_bedrock_server_notification` 目录复制到机器人 Python 启动文件所在的目录。
3. 在 `nonebot.init()` 之后、`nonebot.run()` 之前注册控制台适配器并加载插件。如果项目已经注册了适配器，只需加上最后一行。

   ```python
   from nonebot.adapters.console import Adapter

   nonebot.get_driver().register_adapter(Adapter)
   nonebot.load_plugin("nonebot_plugin_minecraft_bedrock_server_notification")
   ```

启动机器人后，在控制台向它发送命令。下表是使用 NoneBot2 2.5.0、Console Adapter 0.10.0 和默认命令前缀时收到的回复。

| 命令 | 回复 |
| --- | --- |
| `/weather AcmeCorp` | 连续两条 `AcmeCorp` |
| `/天气` | 一条 `请输入要查询的地点` |

## 相关工具

| 工具 | 适用场景 |
| --- | --- |
| 本插件 | 在 NoneBot 控制台试用中英文命令，查看不带参数时的提示。 |
| [NoneBot2 内置 echo 插件](https://github.com/nonebot/nonebot2/blob/master/nonebot/plugins/echo.py) | 用 `/echo` 将非空消息回发一次，保留原消息的各个消息段。 |
| [mcstatus](https://mcstatus.readthedocs.io/en/stable/#bedrock-edition) | 用 Python 查询基岩版服务器的在线人数和响应延迟。 |

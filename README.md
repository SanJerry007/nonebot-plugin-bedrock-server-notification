# NoneBot2 Console Echo Example

[简体中文](README_CN.md)

A NoneBot2 console plugin that echoes text sent with `/weather` or `/天气`.

The command reads plain text and sends it twice. An empty argument prompts for a location. [Command handler](nonebot_plugin_minecraft_bedrock_server_notification/__init__.py)

## Run from Source

1. Clone this repository. In your NoneBot2 project's Python environment, run `python -m pip install nonebot-adapter-console`.
2. Copy the `nonebot_plugin_minecraft_bedrock_server_notification` directory beside your bot's Python entry point.
3. After `nonebot.init()` and before `nonebot.run()`, register the console adapter and load the plugin. If the project already registers the adapter, add only the last line.

   ```python
   from nonebot.adapters.console import Adapter

   nonebot.get_driver().register_adapter(Adapter)
   nonebot.load_plugin("nonebot_plugin_minecraft_bedrock_server_notification")
   ```

Start the bot and address a command to it in the console. These replies were observed with NoneBot2 2.5.0 and Console Adapter 0.10.0 using the default command prefix.

| Command | Replies |
| --- | --- |
| `/weather AcmeCorp` | `AcmeCorp` twice |
| `/天气` | `请输入要查询的地点` once (asks for a location) |

## Related Tools

| Tool | When to Use It |
| --- | --- |
| This plugin | Try the two command names and the empty-argument prompt in a NoneBot console. |
| [NoneBot2 built-in echo](https://github.com/nonebot/nonebot2/blob/master/nonebot/plugins/echo.py) | Use `/echo` to repeat a nonempty message once, preserving its message segments. |
| [mcstatus](https://mcstatus.readthedocs.io/en/stable/#bedrock-edition) | Query a Bedrock server from Python for its online player count and response latency. |

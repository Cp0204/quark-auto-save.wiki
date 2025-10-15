`v0.4.6+` 新增 API 接口，用于开发第三方交互，如机器人、油猴脚本等。

网页登录后，可在 `系统配置 - API` 栏获取 Token。

Token 由登录用户名密码加密而来，不支持直接修改，未修改用户名密码的前提下永不过期。

> [!WARNING]
> **注意：Token=身份鉴权，请妥善保管，请勿泄漏，否则有可能泄漏夸克 Cookie，进而泄漏网盘隐私文件。**

## API接口

### /api/add_task

添加任务接口，示例：

```bash
curl --request POST \
  --url 'http://192.168.123.37:5005/api/add_task?token=6bc5d58a60d55bfc' \
  --header 'Content-Type: application/json' \
  --data '{
    "taskname": "xxx",
    "shareurl": "https://pan.quark.cn/s/xxx",
    "savepath": "/xxx",
    "pattern": "(.*)\\.(mp4|mkv)",
    "replace": "",
}'
# taskname shareurl savepath 为必须，其他配置项可选
```

成功响应格式：

```json
{
  "success": true,
  "code": 0,
  "message": "任务添加成功",
  "data": {
    "taskname": "string",
    "shareurl": "string",
    "savepath": "string",
    // 其他添加的任务配置项
  }
}
```

## 其他原有接口

原用来 WebUI 使用，不一一说明，具体实现可在前端抓包参考，均已支持 Token 访问 (URL?token=6bc5d58a60d55bfc) 。

* `/data` (GET)：获取整体配置数据
* `/update` (POST)：更新整体配置数据
* `/run_script_now` (POST)：运行脚本任务
  1. 运行全部任务：不传 body
  2. 运行单个任务：无须保存配置，body 直接传参
      ```json
      {
        "tasklist": [
          {
            "taskname": "测试",
            "shareurl": "",
            "savepath": "/测试"
          }
        ]
      }
      ```
  3. 运行cookie和通知测试：无须保存配置，body 直接传参
      ```json
      {
        "quark_test": true,
        "cookie": "xxx",
        "push_config": {
          "QUARK_SIGN_NOTIFY": true,
          "其他推送渠道//此项可删": "配置方法同青龙"
        }
      }
      ```



## 生态项目

以下展示 QAS 生态项目，包括官方项目和第三方项目。

### 官方项目

* [QAS一键推送助手](https://greasyfork.org/zh-CN/scripts/533201-qas一键推送助手)

  油猴脚本，在夸克网盘分享页面添加推送到 QAS 的按钮

* [SmartStrm](https://github.com/Cp0204/SmartStrm)

  STRM 文件生成工具，用于转存后处理，媒体免下载入库播放。

### 第三方开源项目

> [!TIP]
>
> 以下第三方开源项目均由社区开发并保持开源，与 QAS 作者无直接关联。在部署到生产环境前，请自行评估相关风险。
>
> 如果您有新的项目没有在此列出，可以通过 Issues 提交。

* [nonebot-plugin-quark-autosave](https://github.com/fllesser/nonebot-plugin-quark-autosave)

  QAS Telegram 机器人，快速管理自动转存任务

* [Astrbot_plugin_quarksave](https://github.com/lm379/astrbot_plugin_quarksave)

  AstrBot 插件，调用 quark_auto_save 实现自动转存资源到夸克网盘

* [Telegram 媒体资源管理机器人](https://github.com/2beetle/tgbot)

  一个功能丰富的 Telegram 机器人，专注于媒体资源管理、Emby 集成、自动下载和夸克网盘资源管理。

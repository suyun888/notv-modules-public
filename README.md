# Notv Modules Public

Notv tvOS / iOS 的公开模块导入包与索引。模块源码仍保存在私有仓库维护；这里提供可直接导入的 `.notvmodule` 包、版本号、大小与 SHA-256。

公开包默认直连各模块原始上游域名，不内嵌 RENNET 中转。需要代理时，在 Notv 的模块设置里为对应模块填写 HTTP 代理地址（`http://主机:端口`），模块自己的请求会走该代理。

- `mytv` 不发布，因此本仓库不包含 mytv 模块包。
- 哔哩哔哩 1.0.7 与腾讯视频 1.0.9 随包携带 CA 根证书，修复 tvOS 上嵌入 Python 校验证书失败导致的「无法连接网络」。哔哩哔哩会员最高清晰度（1080P+/4K）通过模块本机 HLS 代理输出，播放拉取并发调整为 4 路；腾讯视频自动选择片源最高可用清晰度，并在模块内通过本机 MP4 中转按 4 路并发拉取，同一秒的弹幕按亚秒级依次滑入。两个模块的账号检测遇到短暂网络故障时自动重试，并回退到 24 小时内最近一次成功状态。腾讯视频 QQ 与微信登录二维码遇到短暂网络故障或服务端异常时自动重试；哔哩哔哩登录二维码放宽单次等待，沿用已缓存的访客 Cookie，遇到风控拒绝时补取访客 Cookie 重试，并把连接中断类协议错误纳入重试。
- `music` 为独立音乐模块，模块自行请求上游并通过本地流接口输出音频；在模块详情配置 HTTP 代理后，搜索、取链与音频数据均走该代理。
- `xptv` 使用原 MacCMS 上游源与用户代理，不再固定经 RENNET 中转。
- 口水包 0.2.7 随包提供人设、复盘指令和头像画面，图标样式由模块声明，不再与 App 绑定。tvOS 2.1.6 (130) 起，在「设置 → 模块 → 口水包 → 配置」填写模型接口、模型名和 API Key。模块详情中的代理应用于模型请求和连接测试。

## 导入 / 更新链接

| 模块 | 版本 | 类型 | 导入链接 |
| --- | --- | --- | --- |
| 哔哩哔哩 | 1.0.7 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/bilibili.notvmodule |
| 红果短剧 | 1.0.2 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/hongguo.notvmodule |
| 黄果短剧 | 1.2.1 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/huangguo.notvmodule |
| Hentaimama | 1.0.1 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/hentaimama.notvmodule |
| 虎牙直播 | 1.3.1 | live | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/huya.notvmodule |
| 麻豆社 | 1.0.4 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/madou.notvmodule |
| 腾讯视频 | 1.0.9 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/tencent.notvmodule |
| 音乐 | 1.1.0 | music | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/music.notvmodule |
| XPTV 点播 | 1.0.2 | vod | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/xptv.notvmodule |
| 口水包 | 0.2.7 | AI 陪看 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/ai-pet.notvmodule |

也可以在 Notv 的模块管理里填入对应 `.notvmodule` 链接导入；已启用自动更新的模块会在版本提高时从同一仓库更新。

`index.json` 提供每个模块的 `id`、`version`、`file`、`url`、`size` 和 `sha256`。

## 代理说明

- 哔哩哔哩、红果、黄果、Hentaimama、虎牙、麻豆社、腾讯视频、XPTV、音乐 均由模块自行请求上游；在 Notv 模块详情里配置 HTTP 代理后，模块通过 `data_dir/proxy.txt` 读取该代理。
- 红果短剧 1.0.2 起由模块自带本机播放引擎、目录扩展、证书与加密依赖，不再依赖宿主内置组件；当前引擎不读取模块代理。
- 所有包均不包含 `relay.json`、`proxy.txt`、Cookie 或登录数据。

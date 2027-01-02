# Notv Modules Public

Notv tvOS / iOS 的公开模块导入包与索引。模块源码仍保存在私有仓库维护；这里提供可直接导入的 `.notvmodule` 包、版本号、大小与 SHA-256。

**第一次用？先看[安装与逐模块教程](使用教程.md)**，再在 NOTV 的「设置 → 模块中心 → 模块仓库 → 添加仓库」粘贴：

```text
https://raw.githubusercontent.com/suyun888/notv-modules-public/main/index.json
```

## tvOS 3.0 模块更新

- `ai-pet` 0.3.0 改为按场景接台词、弹幕与短评，区分玩笑、猜测和已播内容，减少凭空点名与剧透。更新后请按提示重新授权。语气预览、气泡换边和播放时的原文核验需配套新版 tvOS 客户端。
- `music` 1.5.1 按来源区分歌单标签、单曲榜单、专辑地区和歌手分类。单曲一次只选一个榜单，可叠加语种；歌手可按首字母筛选。需要支持新版分类页的客户端。
- `music` 1.5.0 新增歌单、单曲、专辑、歌手四类目录，按内容类型提供地区、语种、风格等条件。支持新版分类页的 Apple TV 客户端可聚焦切换、下移收起筛选、自动加载下一页。旧客户端继续显示横排栏目，更新模块不会改变遥控器交互。
- `music` 1.4.0 新增歌曲热评汇总。支持此功能的客户端在播放页自动滚动展示，评论末尾注明来源。旧版客户端可正常播放，但只更新模块不会出现热评栏。
- 7 个点播模块的顶部推荐海报只展示节目信息，详情从节目卡片进入，搜索保留在右上角。新版 tvOS 可从模块详情查看使用教程，并在模块代理地址留空时使用已开启的全局代理。两个分级入口仍要求确认。
- 直播频道去重，旧频道表和音乐栏目使用缓存时会标识。TVBox 首次进入可直接配置；已验证的 HTTPS 单订阅在读取列表时按 6 小时检查，仅自动接受原来源范围内的 Type-0/1/4 数据站。
- 陪看在模块中心配置并授权；原盘菜单属于实验功能，从兼容光盘的蓝光菜单进入。专用页面继续由 NOTV 绘制。本轮界面以 Apple TV 的 3.0 为准，旧版及其他平台显示可能不同。
- 新装 3.0 的全局「自动更新」默认关闭。需要自动升级时请手动打开；「检查更新」用于立即检查。刷新目录与下载新模块是不同操作。公开包默认不带个人服务地址，模块代理仅影响接入该代理的请求。

- `mytv` 不发布，因此本仓库不包含 mytv 模块包。

### 历史变更（非当前版本号，当前版本见表格）
- `madou` 1.0.9 和 `huangguo` 1.2.9 在模块内自动以 8、12、16 路预取 HLS 分片，支持直连和已配置的中转。更新模块即可，不需要更新 App。播放器显示的是本机请求数，不是模块上游预取数。
- `bilibili` 1.0.9 在缺少 PyCryptodome 时使用 NOTV 内置的系统加密接口完成续期，兼容压缩和嵌套标签的续期页。
- `tencent` 1.0.10 跳过缺少播放地址的画质项，支持同一响应中的备用地址，并单独提示上游的 80.18 限制。两个模块在重载或停用时都会停止旧的续期任务。
- ***** 1.0.7 与 ***** 1.0.9 随包携带 CA 根证书，修复 tvOS 上嵌入 Python 校验证书失败导致的「无法连接网络」。***** 会员最高清晰度（1080P+/4K）通过模块本机 HLS 代理输出，播放拉取并发调整为 4 路；***** 自动选择片源最高可用清晰度，并在模块内通过本机 MP4 中转按 4 路并发拉取，同一秒的弹幕按亚秒级依次滑入。两个模块的账号检测遇到短暂网络故障时自动重试，并回退到 24 小时内最近一次成功状态。***** QQ 与微信登录二维码遇到短暂网络故障或服务端异常时自动重试；***** 登录二维码放宽单次等待，沿用已缓存的访客 Cookie，遇到风控拒绝时补取访客 Cookie 重试，并把连接中断类协议错误纳入重试。
- `tvbox` 0.3.3 修复 Type-3 猫源把无后缀、PHP 地址的 HLS 或 MP4 误判为不可播放的问题。新识别的 TS 播放列表优先使用 MPV，改善部分 HEVC 线路有声无画的问题。遇到网页、空地址或连接失败会提示原因。已配置的 `cat/index.js.md5` 或 `api.json` 可继续使用。适用于 NOTV 2.2.1 的 Apple TV 191、iPhone／iPad 192。
- `music` 1.3.0 修复影视说明导致的歌名误判和过期地址重试。启动时及运行期间每 15 分钟检查 GitHub 上的酷我、QQ 音源规则，只读取已支持的接口参数，不执行远端脚本；同步失败沿用上次配置。同步、搜索、取链和本地音频流均使用模块的 HTTP 代理设置。
- `xptv` 1.1.0 将 17 个 MacCMS 站点聚合为单入口：搜索与分类跨站合并去重，详情按站点列出可用/失效线路并在打开时抽样探活首集地址；使用原 MacCMS 上游源与用户代理，不再固定经 RENNET 中转。
- ***** 0.2.7 随包提供人设、复盘指令和头像画面，图标样式由模块声明，不再与 App 绑定。tvOS 2.1.6 (130) 起，在「设置 → 模块 → ***** → 配置」填写模型接口、模型名和 API Key。模块详情中的代理应用于模型请求和连接测试。

## 导入 / 更新链接

| 模块 | 版本 | 类型 | 导入链接 |
| --- | --- | --- | --- |
| ***** | 1.1.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/bilibili.notvmodule |
| ***** | 1.1.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/hongguo.notvmodule |
| ***** | 1.3.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/huangguo.notvmodule |
| ***** | 1.1.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/hentaimama.notvmodule |
| ***** | 1.4.0 | 直播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/huya.notvmodule |
| ***** | 1.1.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/madou.notvmodule |
| ***** | 1.1.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/tencent.notvmodule |
| ***** | 1.5.1 | 音乐 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/music.notvmodule |
| ***** | 1.2.1 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/xptv.notvmodule |
| ***** | 0.3.0 | 人工智能陪看 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/ai-pet.notvmodule |
| bdj-menu | 0.3.1 | 蓝光菜单（实验） | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/bdj-menu.notvmodule |
| TVBox 通用源 | 0.4.0 | 视频点播 | https://raw.githubusercontent.com/suyun888/notv-modules-public/main/packages/tvbox.notvmodule |

也可以在 Notv 的模块管理里填入对应 `.notvmodule` 链接导入；已启用自动更新的模块会在版本提高时从同一仓库更新。

`index.json` 提供每个模块的 `id`、`version`、`file`、`url`、`size` 和 `sha256`。

## 代理说明

- *****、*****、*****、*****、*****、*****、*****、*****、***** 均由模块自行请求上游；在 Notv 模块详情里配置 HTTP 代理后，模块通过 `data_dir/proxy.txt` 读取该代理。
- ***** 1.0.2 起由模块自带本机播放引擎、目录扩展、证书与加密依赖，不再依赖宿主内置组件；当前引擎不读取模块代理。
- 所有包均不包含 `relay.json`、`proxy.txt`、Cookie 或登录数据。

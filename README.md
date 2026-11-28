# DSH 活动头像

[English](README.en.md) · [下载 v0.2.1](https://github.com/wgytcdx/dsh-typing-buddy/releases/tag/v0.2.1) · [MIT 许可证](LICENSE)

参考 Muse 的活动头像场景，在 DeepSeek Harness（DSH）右上角用头像显示当前活动。头像下方独立显示名称和状态。点击头像可看最近活动，右键可调整外观。

![DSH 活动头像、当前状态与最近活动面板](docs/market/activity.png)

## 界面展示

| 空闲 | 正在制作 | 正在回复 |
| :---: | :---: | :---: |
| <img src="docs/market/state-idle.png" width="150" alt="空闲时显示小鲸鱼名称"> | <img src="docs/market/state-making.png" width="150" alt="正在制作"> | <img src="docs/market/state-working.png" width="150" alt="正在回复"> |
| **跳支舞** | **搞定啦** | **正在思考** |
| <img src="docs/market/state-dance.png" width="150" alt="跳支舞"> | <img src="docs/market/state-done.png" width="150" alt="完成时显示搞定啦和金色边框"> | <img src="docs/market/state-thinking.png" width="150" alt="正在思考"> |

### macOS 桌面悬浮窗

<img src="docs/market/desktop-overlay.png" width="120" alt="macOS 桌面悬浮窗显示头像、名称、制作状态和关闭按钮">

DSH 窗口隐藏后，桌面伴侣可以继续显示名称和状态。此效果需要单独运行 macOS 伴侣程序。

## 功能

- **跟随活动**：会话、工具和后台任务进入思考、制作、等待、重连等状态时，头像旁的文案随之更新。
- **外观设置**：自定义头像名称和尺寸，也可调整文字框内边距、位置、主题和空闲问候。拖动后会记住位置。
- **按状态配置头像**：内置小鲸鱼主图和 6 段静音视频，覆盖空闲、思考、制作、等待、完成和跳舞。可替换各状态的静态图片或视频。视频无法播放时显示该状态的图片，未设置图片时使用主头像。
- **活动面板**：查看当前状态和最近活动。窗口隐藏时暂停视频，可跟随系统的减少动态效果设置。

## 安装与更新

已验证 DSH `0.2.1-rc.2`。插件包标识为 `dsh-typing-buddy`，需要带 Web 界面的 DSH。

**桌面版**：打开「插件 → 添加插件」，选择 GitHub 来源，输入 `wgytcdx/dsh-typing-buddy` 并启用。也可下载 [预构建包](https://github.com/wgytcdx/dsh-typing-buddy/releases/download/v0.2.1/dsh-typing-buddy-0.2.1.tgz)，解压后用「本地目录」选择包含 `package.json` 的 `package` 目录。

**Web 版**：在 Node.js 22 环境中，用 DSH CLI 把指定版本加入 `web` profile。

```bash
dsh plugin --profile web add 'github:wgytcdx/dsh-typing-buddy#v0.2.1'
dsh --profile web
```

更新时，在插件管理页使用同一来源切换版本。Web 版可用目标版本的 tag 重跑安装命令。卸载时，在桌面插件详情选择「卸载」，或执行 `dsh plugin --profile web remove dsh-typing-buddy`。

## 使用

| 操作 | 效果 |
| --- | --- |
| 点击头像或名称 | 打开活动、外观和形象面板 |
| 右键头像 | 直接打开外观设置 |
| 拖动头像 | 调整位置 |
| 「形象 → 创建预览候选」 | 读取资产包 JSON 或本机清单，确认后激活 |
| 按 Esc 或点击面板外 | 关闭面板 |

![DSH 内的外观设置](docs/market/appearance.png)

### 替换头像或状态视频

1. 改名称或尺寸时，右键头像，进入「外观」，修改「名字胶囊」或「头像大小」，再点「保存外观」。
2. 换图或视频时，从安装包或仓库复制 [`assets`](assets/) 目录到自己的素材目录。编辑其中的 `default-pack.json`，给 `id` 换一个自定义值，再修改 `portrait`、对应状态的 `poster` 或 `video`。跳舞视频用 `dances[0].video`。文件路径相对于清单所在目录。只想显示静态图时，设置 `poster` 并移除该状态的 `video`。字段示例见[资产包说明](docs/reference.md#资产包)。
3. 点击悬浮头像，进入「形象」，在「资产包 JSON / 本机清单路径」填入 DSH 宿主可读的清单绝对路径。点「创建预览候选」，切换状态检查效果，再点「确认激活此形象」。

升级会保留已激活的自定义形象。需要切回内置形象时，在「形象」点「恢复内置形象」。该操作会清空候选和生成记录，并清理插件生成的文件。自己导入的原始素材会保留。

## 数据与网络

活动状态在 DSH 宿主中处理。插件的 HTTP 路由仅允许通过 DSH 认证的所有者访问，配置写入还检查同源。选用在线媒体时，浏览器会请求该媒体地址。

可选的 Agnes 生成 API 默认关闭。启用并发起请求后，会把提示词和选定的参考图发送给 Agnes，可能消耗额度。

## 开发与反馈

- 活动映射、资产包示例、配置和 HTTP 接口见 [配置参考](docs/reference.md)。
- 开发入口为 `src/client.js` 和 `lib/index.js`。修改客户端后运行构建并提交生成的 `lib/client.js`。
- 生成接口见 [Agnes API](docs/agnes-generation.md)，验证范围见 [验收说明](docs/acceptance.md)。
- 问题或建议可在 [GitHub Issues](https://github.com/wgytcdx/dsh-typing-buddy/issues) 提交。

```bash
npm ci
npm run build
npm run check
npm test
npm run test:browser
```

浏览器测试使用 Playwright Chromium 或已安装的 Chrome。需要下载测试浏览器时运行 `npx playwright install chromium`。

## 许可证

本项目采用 [MIT License](LICENSE)。

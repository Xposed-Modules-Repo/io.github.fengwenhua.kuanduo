# 酷安 Duo

> [!IMPORTANT]
> **酷安 Duo 安装包获取方式**
>
> 当前新版签名 APK 通过作者微信提供。请扫码添加 **江南小虫虫**，备注 **「酷安」**，联系作者获取安装包。可先体验免费试用，正式激活赞助金额为 **29.9 元**。购买前请在「激活」页确认「测试服务器连接」成功。
>
> **免费试用为 2 小时，仅包含首页主导航适配。** 图文详情、视频及完整页面适配属于正式授权功能。
>
> **授权使用声明：** 经确认存在破解、恶意篡改或绕过授权的行为，将回收相关激活码并撤销授权，包含已付费的授权。法律另有规定的除外。
>
> <img src="docs/sponsor-wechat.png" alt="江南小虫虫的微信好友二维码" width="190">

为小米 18 Fold 上的酷安调整折叠屏布局。竖屏采用玻璃底栏，横屏导航位于右侧。图文支持可调宽度的左右分栏，视频使用同步显示的玻璃控制栏。适配页面使用时间和状态圆环，支持系统面板手势和对齐校准。

## 免费试用与正式激活

| 功能 | 免费试用 | 正式激活 |
| --- | --- | --- |
| 内外屏横竖屏主导航（底部或右侧玻璃导航、滑选、切换首页、数码、发现、我的及发布入口） | 支持 | 支持 |
| 自定义顶栏、时间、电量与信号圆环、系统状态栏适配 | 保留酷安和系统的原生样式 | 支持 |
| 图文详情分栏及互动栏、视频控制栏与评论区、搜索、酷图、商品详情等页面适配 | 保留原生布局 | 支持 |
| 授权时长 | 同一设备免费领取一次，连续 2 小时 | 永久激活 |

**领取试用**

1. 安装模块并在 LSPosed 启用酷安作用域，先打开酷安完成设备登记。
2. 返回酷安 Duo 的「激活」页，点击「免费试用 2 小时」，完成联网验证后即可体验。
3. 从领取成功开始连续计时，可在激活页查看试用剩余时间。同一设备重新领取、重装或升级 Duo 都沿用首次截止时间，到期后自动恢复原生界面。

**正式激活**

1. 在酷安 Duo 的「激活」页点击「测试服务器连接」，确认连接成功后，再联系作者购买正式激活。
2. 打开酷安完成设备登记，返回「激活」页点击「复制授权请求」，将完整请求发送给作者。
3. 粘贴作者提供的授权包，再次测试服务器连接，成功后点击激活。

旧版离线激活码需要联系作者确认迁移并获取新版授权包。

## 版本发布说明

**最新更新 · 0.1.176 · 2026-12-21（北京时间）**

- 改善首页与「我的」等主标签切换时的首帧和顶栏交接，等待目标页面布局完成后同步更新内容与顶栏，减少旧布局闪现和抖动。
- 更新正式激活流程，支持购买前的服务器连接测试和同机重装恢复。新增每台设备一次的两小时首页主导航免费试用。
- 视频保持原画幅，支持留边虚化。视频操作栏采用与首页导航一致的玻璃效果，半透明底叠在实际播放画面上，底部渐变覆盖全宽。
- 视频评论区支持竖屏从底部展开、横屏侧边展开及开合动画，并可拖动分隔线调整视频与评论区的显示比例。操作栏会随评论区状态调整。
- 统一外屏竖屏的顶栏间距和摄像头避让，将首页搜索入口移到状态区旁边，优化用户主页资料区的滚动收起动画。
- 优化玻璃绘制与信息流滚动，改善首页和图文详情的进退场，以及下拉通知中心、控制中心的交接。
- 继续支持酷安 16.7.5（2612081）和 16.7.3（2611121）。

本次先公布更新说明，安装包通过上方公告的方式获取。

[查看完整版本更新记录](docs/CHANGELOG.md)

## 效果预览

以下为正式授权功能的效果预览，截图来自小米 18 Fold 上运行的酷安 Duo 0.1.149 正式版，均已添加对应姿态的设备外框。点击截图可查看大图。

### 首页与悬浮导航

竖屏从底部切换首页、数码、发现和我的，横屏把导航移到右侧。沿导航拖动时，玻璃选中区域会跟随手指。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="docs/previews/home-cover-portrait-framed.webp"><img src="docs/previews/home-cover-portrait-framed.webp" width="240" alt="外屏竖屏首页，悬浮玻璃导航位于底部"></a> | <a href="docs/previews/home-inner-portrait-framed.webp"><img src="docs/previews/home-inner-portrait-framed.webp" width="240" alt="内屏竖屏首页，顶栏保留搜索框，底部为悬浮导航"></a> |
| 横屏 | <a href="docs/previews/home-cover-landscape-framed.webp"><img src="docs/previews/home-cover-landscape-framed.webp" width="400" alt="外屏横屏首页，悬浮导航位于右侧"></a> | <a href="docs/previews/home-inner-landscape-framed.webp"><img src="docs/previews/home-inner-landscape-framed.webp" width="400" alt="内屏横屏首页，宽幅信息流与右侧悬浮导航"></a> |

### 图文详情

横屏左侧看图，右侧看正文和评论，可以拖动中间的分隔线调整宽度。竖屏在底部操作栏点赞、收藏、查看评论和分享。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="docs/previews/post-cover-portrait-framed.webp"><img src="docs/previews/post-cover-portrait-framed.webp" width="240" alt="外屏竖屏图文，图片下方为悬浮互动栏"></a> | <a href="docs/previews/post-inner-portrait-framed.webp"><img src="docs/previews/post-inner-portrait-framed.webp" width="240" alt="内屏竖屏图文，底部提供点赞、收藏、评论和分享"></a> |
| 横屏 | <a href="docs/previews/post-cover-landscape-framed.webp"><img src="docs/previews/post-cover-landscape-framed.webp" width="400" alt="外屏横屏图文，左图右文，操作按钮在右侧"></a> | <a href="docs/previews/post-inner-landscape-framed.webp"><img src="docs/previews/post-inner-landscape-framed.webp" width="400" alt="内屏横屏图文，左侧图片，右侧正文和评论，中间可调整分栏"></a> |

### 视频播放

点按画面可呼出进度条与播放、互动控件，横屏把操作集中到右侧。

| 外屏竖屏 | 内屏横屏 |
| --- | --- |
| <a href="docs/previews/video-cover-portrait-framed.webp"><img src="docs/previews/video-cover-portrait-framed.webp" width="240" alt="外屏竖屏视频，右侧显示点赞、收藏、评论与分享"></a> | <a href="docs/previews/video-inner-landscape-framed.webp"><img src="docs/previews/video-inner-landscape-framed.webp" width="400" alt="内屏横屏视频，右侧玻璃操作栏和底部播放进度条"></a> |

## 使用

1. 按上方说明联系作者获取并安装 APK。
2. 在 LSPosed 启用酷安 Duo，勾选酷安及系统界面作用域，打开模块设置页后重新打开酷安。系统界面作用域建议正式激活用户启用。
3. 按上方「免费试用与正式激活」步骤领取试用或激活。「激活 → 赞助支持」提供作者微信二维码。
4. 「关于 → 检查更新」用于查询公开版本。暂停公开发布期间，请通过微信联系作者获取新版 APK。
5. 「设置 → 问题反馈」可以开启诊断录制、前往酷安复现并导出 ZIP。日志由你选择是否分享。
6. 「设置」顶部显示当前酷安构建及兼容状态。点「支持版本」可查看已适配的版本和构建号。

模块包名为 `io.github.fengwenhua.kuanduo`。仅适配小米 18 Fold，已适配酷安 16.7.5（2612081）和 16.7.3（2611121）。

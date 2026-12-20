# 酷安 Duo

> [!IMPORTANT]
> 受破解影响，酷安 Duo 已暂停公开发布。在授权机制更新前，请扫码添加作者微信，备注「酷安」。
>
> 作者微信昵称为 **江南小虫虫**。赞助 **29.9 元**后，作者通过微信发送 APK 安装包。
>
> <img src="docs/sponsor-wechat.png" alt="江南小虫虫的微信好友二维码" width="190">

为小米 18 Fold 上的酷安调整折叠屏布局。竖屏采用玻璃底栏，横屏导航位于右侧。图文支持可调宽度的左右分栏，视频使用同步显示的玻璃控制栏。适配页面使用时间和状态圆环，支持系统面板手势和对齐校准。

## 版本发布说明

**0.1.154 · 2026-12-11 17:57（北京时间）**

- 时间和圆环可以分别设置为在内外屏、仅内屏或仅外屏显示，也可以全部关闭。
- 对齐首页、数码、发现、用户主页和图文详情的顶部操作。修复竖屏数码、发现的消息按钮与状态区重叠，并缩小外屏横屏只显示时间或圆环时的右上留白。
- 话题、数码详情和用户主页置顶栏统一使用线条关注图标。修复话题关注按钮在滚动置顶时滑进状态区的问题。
- 适配「数码 → 数码库」的商品详情操作栏，支持对比、关注、打分、购买和随滚动切换的发布或刷新入口。
- 改善酷图进入、退出和操作栏开合的过渡。隐藏操作栏时恢复原生「设为壁纸」按钮，并保持缩略图位置稳定。
- 补齐好物榜与「我的 → 设置」子页顶栏的适配。

[查看完整版本更新记录](docs/CHANGELOG.md)

## 效果预览

以下截图来自小米 18 Fold 上运行的酷安 Duo 0.1.149 正式版，均已添加对应姿态的设备外框。点击截图可查看大图。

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
2. 在 LSPosed 启用酷安 Duo，勾选酷安及系统界面作用域，打开模块设置页后重新打开酷安。
3. 首次可离线试用 30 分钟。「授权 → 赞助支持」提供作者微信二维码。赞助金额为 29.9 元，添加时备注「酷安」，私聊发送设备码可获取本机激活码。
4. 「关于 → 检查更新」用于查询公开版本。暂停公开发布期间，请通过微信联系作者获取新版 APK。
5. 「设置 → 问题反馈」可以开启诊断录制、前往酷安复现并导出 ZIP。日志由你选择是否分享。
6. 「设置」顶部显示当前酷安构建及兼容状态。点「支持版本」可查看已适配的版本和构建号。

模块包名为 `io.github.fengwenhua.kuanduo`。主要验收设备为小米 18 Fold，测试宿主为酷安 16.7.3。

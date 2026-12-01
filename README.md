# 从即梦AI下载无水印视频和图片 Download Origin Video from JiMeng without Watermark

* * *

这 曾 是一个可以让你 _[即梦AI（jimeng.jianying.com）](https://jimeng.jianying.com)_ 下载无水印视频和图片 的 userscript 。

**重要提示**：此脚本可能会随着 _[即梦AI（jimeng.jianying.com）](https://jimeng.jianying.com)_ 网站的更新而失效。

* * *

## 重要变更提示

（由新到旧）

### 2026.11.30 字节&即梦再次封杀通过直接下载预览视频的方式获取无水印图片和无水印视频的方法。

过于似曾相识所以有点蚌埠住。

包括不论是新生成的内容还是历史内容，目前预览图均在左上角包含「AI生成」水印。

非会员在关闭「导出内容去除AI生成水印」后，官方下载按钮的下载图片会同时包含 左上角包含「AI生成」水印 和 右下角 「即梦AI」品牌水印。

非会员在开启「导出内容去除AI生成水印」后，官方下载按钮的下载图片仅包含 右下角 「即梦AI」品牌水印。

请大家自行想方法获取 即梦无水印内容 的方法 ^_^ 。

### 2026.01.20 字节&即梦 目前提供了去除预览视频水印的选项。现在 **又能** 使用下载预览视频的方式下载无水印图片视频了。

注意：只有在启用去除水印之后，新生成的内容才不具有左上角AI水印。

### 2025.07.10 **即梦已经封杀了从网站上通过下载预览视频的方式获取无水印视频的方法，此脚本已因为即梦的更新而失效。**

即梦已经封杀了从网站上通过下载预览视频的方式获取无水印视频的方法，此脚本已因为即梦的更新而失效。

目前网页端给出的预览视频已自带水印，且其 _下载_ 功能下载的内容会在预览视频上再次增加水印。

请大家自行找其他方法获取 从即梦下载无水印视频 的方法。

* * *

## 使用说明

**请遵守法律、行政法规，尊重社会公德和伦理道德。如您生成或使用的内容导致公众混淆或者误认，因此所发生的后果和责任均由您自行承担。**

### 安装

#### ①安装用户脚本管理器

用户需先安装用户脚本管理器，推荐使用 **[篡改猴/油猴（Tampermonkey）](https://www.tampermonkey.net/)**：

-   [火狐附加组件](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)
-   [Chrome 应用商店 扩展程序](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=zh-CN)
-   [Microsoft Edge 外接程序](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd?hl=zh-CN&gl=CN)

或其他同类扩展程序。用户脚本管理器的安装等相关资料均可参见 [Greasy Fork](https://greasyfork.org/)。

#### ②安装本用户脚本

在完成安装用户脚本管理器后，安装本用户脚本。以下提供几个安装渠道：

-   【推荐】Greasyfork脚本安装地址：<https://greasyfork.org/scripts/541644>，点击页面上的 _安装此脚本_ 即可。
-   （Greasyfork镜像站）Greasyfork.icu脚本安装地址：<https://greasyfork.icu/zh-CN/scripts/541644>，点击页面上的 _安装此脚本_ 即可。
-   如果您访问 greasyfork.org 有困难，可以尝试这个 [GitHub链接](https://github.com/catscarlet/Download-from-JiMeng-without-Watermark/raw/refs/heads/main/Download-from-JiMeng-without-Watermark.user.js) 进行安装。注意这个链接指向的地址为本项目的仓库，对应的文件可能比 Greasyfork 要新且可能包含一些新功能和不稳定的更改。

请注意：本脚本仅在 「Greasyfork 」与「GitHub」上进行发布和维护。对于镜像站可能产生的包括且不限于安全相关的问题概不负责。

### 使用

_（部分截图为旧版截图，不影响操作流程）_

#### 1. 打开即梦的去除水印

首先在即梦的界面，右上角点击头像展开菜单，然后点击【系统设置】中的【AI生成水印设置】，启用【去除水印】

![screenshot_remove_watermark_btn-p1-20260910](screenshots/screenshot_remove_watermark_btn-p1-20260910.webp)

![screenshot_remove_watermark_btn-p2.webp](screenshots/screenshot_remove_watermark_btn-p2.webp)

注意：只有在启用去除水印之后，新生成的内容才不具有左上角AI水印。

#### 2. 无水印预览视频下载

成功安装本脚本后，在生成页面的视频内容下会新增一个 **「预览视频下载」** 按钮。在视频详情页的右上角操作区也会新增一个 **「预览视频下载」** 按钮。点击后会下载文件名为 _提示词_ 的无水印视频文件。如果提示词为空，则文件名将变为 _无提示词+当前页面的时间戳_ 。

![screenshot_video_download_btn_in_timeline.webp](screenshots/screenshot_video_download_btn_in_timeline.webp)

![screenshot_video_download_btn_in_detail.webp](screenshots/screenshot_video_download_btn_in_detail.webp)

#### 3. 无水印预览图片下载

与下载 **无水印预览视频** 不同，下载 **无水印预览图片** 需要用户点击对应的图片，然后在图片详情页中，**再次** 点击预览图，这时在新打开的全屏预览图片上才会出现 **「下载预览图片」** 按钮。点击后会下载文件名为 _提示词+当前页面的时间戳_ 的无水印视频文件。如果提示词为空，则文件名将变为 _无提示词+当前页面的时间戳_ 。默认文件格式为 `WebP` 。

![screenshot_image_download_btin_in_detail_1.webp](screenshots/screenshot_image_download_btin_in_detail_1.webp)

![screenshot_image_download_btin_in_detail_2.webp](screenshots/screenshot_image_download_btin_in_detail_2.webp)

（请注意，Win7/Win8/Win8.1 以及之前的操作系统不原生支持 WebP 图片格式，Win10 仅对 WebP 格式部分原生支持。如有需要，请自行使用 **ImageMagick** 或 **GIMP** 或 其他图片处理工具 转换图片格式）

### 兼容性

脚本可正确在以下用户脚本管理器中运行：

-   Tampermonkey: 5.3.3
-   Tampermonkey Legacy (MV2): 5.1.1

脚本可正确在以下浏览器中运行：

-   Firefox: 140.0.2
-   Firefox ESR: 115.25.0esr (Win7 可用)
-   Chrome: 109.0.5414.120 (Win7 可用)

### 已知问题

-   关于 Seedance 2.0 Fast「预览视频」与「官方下载」两个文件大小差别很大的情况：<https://github.com/catscarlet/Download-from-JiMeng-without-Watermark/discussions/3#discussion-9719092>
-   「扩图」功能无法获得原图提示词；「局部重绘」只能获得重绘提示词；

* * *

## 效果图

### 16:9

![comparison_16to9.webp](screenshots/comparison_16to9_010.webp)

### 9:16

![comparison_16to9.webp](screenshots/comparison_9to16_010.webp)

* * *

## 源码

Github： <https://github.com/catscarlet/Download-from-JiMeng-without-Watermark>

* * *

## LICENSE

This project is licensed under **GNU AFFERO GENERAL PUBLIC LICENSE Version 3**

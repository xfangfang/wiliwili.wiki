# 欢迎来到 wiliwili 的 Wiki
这篇文档包含了关于 wiliwili 一切你需要了解的信息


> ⚠️ 注意：此文档正在编辑中，部分内容不一定与当前的正式版一致。  
> 如果文档中标注出某些功能无法在正式版本上使用，可以下载[测试版](https://github.com/xfangfang/wiliwili/actions/workflows/build.yaml)。

本文档包含：

- 下载安装
- 使用指南
- 合理配置
- 开发指南

# 1. 下载安装
 - Steam Deck  
   >  ⚠️ SteamDeck 的处理器是 x86 架构的，不要下载 ARM 架构的安装包  

   请参考：[#41](https://github.com/xfangfang/wiliwili/discussions/41)  
 - 树莓派  
   请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)  
 - 从包管理器安装  
   请参考：[#92](https://github.com/xfangfang/wiliwili/discussions/92)  
 - 其他（Windows / macOS / Linux / Nintendo Switch）  
   参考 [项目首页](https://github.com/xfangfang/wiliwili) 说明下载安装即可  
 - 测试版  
   可以从 [Github-Actions](https://github.com/xfangfang/wiliwili/actions/workflows/build.yaml) 下载自动构建的测试版客户端  
   如果不知道如何从 Github-Actions 下载软件，这里是 [教程](https://xfangfang.github.io/036)
   
   测试版相比 0.6.0 更新的内容：
   - [pc 端] 新增 自动恢复上次使用时软件窗口大小与位置
   - [pc 端] 新增 播放视频时禁止系统休眠 （SteamDeck 游戏模式暂时没找到办法暂停休眠）
   - [pc 端] 新增 支持树莓派3b/4b 及其他 OpenGL2.1 设备 （需自行编译，见本文第四节）
   - [pc 端] 优化 窗口失去焦点时忽略手柄输入
   - [pc 端] 修复 全屏下多显示器失焦自动隐藏
   - [linux] 修复 部分系统图标显示错误
   - [mac] 修复 黑苹果崩溃
   - [windows] 新增 支持触摸
   - [switch] 新增 支持自定义字体
   - [switch] 修复 底座模式连接网线时底栏显示无wifi信号
   - [switch] 修复 多指触摸同时打开多个页面的情况下使用按键控制可能导致焦点错乱
   - 修复 部分用户点赞投币失效（需要重新扫码登录）
   - 修复 无音频视频无法播放
   - 修复 偶现视频无响应（5s超时后使用备用视频）
   - 修复 直播在网络差时不自动重连
   - 修复 `排行榜`和`每周必看`右上角的按钮无法点击
   - 修复 动态页面偶现api错误
   - 优化 弹幕在视频速度切换时过渡更流畅
   - 优化 长评论显示样式（过长的评论显示“更多”提示，点击可放大展开）
   - 优化 减少图片快速滑动加载时的卡顿
   - 新增 各页面添加刷新按钮，提升鼠标及触屏使用体验
   - 新增 评论弹出与关闭动画、支持emoji和笔记图片
   - 新增 视频卡片支持 webp 更省流量
   - 新增 个人页我的订阅，播放页支持合集
   - 新增 视频字幕，UI倍速控制，视频详细数据展示，播放器可查看视频详细数据（详情见设置/使用工具/使用教程）
   - 新增 播放用户视频时自动加载历史记录
   - 新增 设置：`视频编码`、`视频音质`、`播放后自动退出全屏`、`定时关闭`等等
   - 新增 自定义着色器（详情见本文第三节）
   - 新增 支持自定义硬解与自定义mpv播放配置（详情见本文第三节）
   - 更新了诸多依赖 （满足洁癖程序员）
   - 其他细节修复与调整 （实在是想不起来了）

# 2. 使用指南

PC端键盘快捷键：[#47](https://github.com/xfangfang/wiliwili/discussions/47)  

更多说明可以在应用内找到，入口在：设置 - 实用工具 - 使用教程

如果使用过程中遇到问题，如：黑屏、无法访问网络等，请查阅：[#反馈问题前要做的事](https://github.com/xfangfang/wiliwili#反馈问题前要做的事)  

# 3. 合理配置
本节包含：
 - 自定义界面布局
 - 自定义手柄支持
 - 自定义字体
 - 自定义按键图标
 - 自定义播放器配置
 - 自定义着色器
 - 自定义硬解
 - 自定义视频源格式

在自定义诸多内容前，你需要知道如何打开应用的配置目录，入口在：设置 - 实用工具 - 打开配置目录  
你也可以直接打开配置目录：[#39](https://github.com/xfangfang/wiliwili/discussions/39)

## 自定义界面布局

wiliwili 使用 xml 来布局界面，如果你对当前的界面布局不满意，比如希望默认打开的页面不是首页推荐、想把某个收藏夹放在首页等等 都可以通过自定义布局的方式来修改。

修改布局不需要对编程十分了解，参考已有的布局修改即可。

详细说明：[#94](https://github.com/xfangfang/wiliwili/issues/94)

## 自定义手柄支持

一些玩家使用了目前未被收录的手柄，可能会出现软件无法正确识别按键键位的问题，解决方法是下载或自定义 gamecontrollerdb.txt 放置在配置目录。  
关于这个文件如何生成与如何修改，请参考：[SDL_GameControllerDB](https://github.com/gabomdq/SDL_GameControllerDB/)  
相关讨论：[#54](https://github.com/xfangfang/wiliwili/issues/54)  

## 自定义字体
请参考：[#38](https://github.com/xfangfang/wiliwili/discussions/38)

## 自定义按键图标
请参考：[#38](https://github.com/xfangfang/wiliwili/discussions/38)

## 自定义播放器配置
> 预计 0.7.0 上线，当前可于测试版下载试用

  在配置目录新建 mpv.conf，其中写入 mpv 配置即可，配置内容可前往 [https://mpv.io](https://mpv.io) 查阅。  
  有一些配置指令会和应用内设置冲突导致无法使用，遇到这种情况请发布一个issue讨论。  
  
  例如：针对 switch 用户 为了提升播放性能可以配置如下内容：
```
# 可能会和部分自定义着色器冲突
fbo-format=rgba8
opengl-pbo=yes
```

## 自定义着色器
> 预计 0.7.0 上线，当前可于测试版下载试用

  观看低分辨率视频（尤其是老动画片）时，可以使用自定义着色器来提升画面观感。  

  这是作者正在使用的 shader 配置（按照压缩包内说明使用即可）：[wiliwili_shader.zip](https://github.com/xfangfang/wiliwili/releases/download/v0.1.0/wiliwili_shader.zip)

  如果你想自定义其他 shader，可以遵循下面的流程：

  1. 将你需要的着色器文件放入配置目录下的 `shaders` 文件夹（默认不存在需要自己创建）
  2. 在配置目录下新建一个名为 `pack.json` 的文本文件，在其中写入：
```
{
  "profiles": [
    {
      "name": "SSimSuperRes (这里写自定义的配置名称)",
      "shaders": [
        "SSimSuperRes.glsl （这里写入 shaders 目录下的文件名，可以同时指定多个）",
        "Another.glsl"
      ]
    }
  ]
}
```
  3. 重启应用，在视频播放页点击播放器右上角小齿轮，在弹出的设置页面选择你自定义的配置即可

## 自定义硬解
> 预计 0.7.0 上线，当前可于测试版下载试用

> Nintendo Switch 暂不支持硬解 [libnx#580](https://github.com/switchbrew/libnx/issues/580)

在 mpv 默认识别的硬解在你的设备上不起作用或效果不佳时，可以尝试自定义硬解。  
在自定义硬解前，可以先在设备上直接使用 mpv 调试清楚再修改。
请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)  
Linux用户同时参考：[#105](https://github.com/xfangfang/wiliwili/issues/105)

## 自定义视频源请求内容
> 预计 0.7.0 上线，当前可于测试版下载试用

> 如果应用正常使用无问题，无需查看此节

1. 配置项：`file_format`  
前端入口： `设置/视频格式`，可以在 Dash 与 FLV 中切换。默认 Dash(AVC/HEVC/AV1) 对应的值为 4048; FLV/MP4 对应的值为 0;  
FLV/MP4 只有 1080P 和 360P 两种分辨率，作为Dash格式出错时的备选方案。  
若B站未来变更，在应用未更新前，可以手动去配置文件修改此值。定义见: [#qn视频清晰度标识](https://github.com/SocialSisterYi/bilibili-API-collect/blob/master/docs/video/videostream_url.md#qn视频清晰度标识)

2. 配置项 `video_codec`  
开启 Dash 源后，可选视频编码，推荐PC端搭配硬解选择 HEVC，Switch 选择 AVC  
目前只设置了三个选项，若B站未来支持更多编码，在应用未更新前，可以手动去配置文件修改此值。定义见：[#视频编码代码](https://github.com/SocialSisterYi/bilibili-API-collect/blob/master/docs/video/videostream_url.md#视频编码代码)

3. 配置项 `audio_quality`  
开启 Dash 源后，可选音频音质（暂未支持杜比全景声和Hi-Res）  
目前只设置了三个选项，若B站未来支持更多音频音质，在应用未更新前，可以手动去配置文件修改此值。定义见：[#视频伴音音质代码](https://github.com/SocialSisterYi/bilibili-API-collect/blob/master/docs/video/videostream_url.md#视频伴音音质代码)

# 4. 开发指南
- Linux
- macOS
- Windows
- Nintendo Switch
- 树莓派及其他 OpenGL2.1设备
- 其他非 OpenGL 设备移植

常规开发指南，请参考：[#开发](https://github.com/xfangfang/wiliwili#开发)

Linux开发的额外信息：[#89](https://github.com/xfangfang/wiliwili/discussions/89)

树莓派及其他 OpenGL2.1 设备，请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)

其他非 OpenGL 设备，请参考：[#69](https://github.com/xfangfang/wiliwili/issues/69)



# 欢迎来到 wiliwili 的 Wiki
这篇文档包含了关于 wiliwili 一切你需要了解的信息


> ⚠️ 注意：此文档时时更新中，部分内容不一定与当前的正式版一致。  
> 如果文档中标注出某些功能无法在正式版本上使用，可以下载测试版，详细说明见下方第一节——#下载安装。

本文档包含：

- 下载安装
- 使用指南
- 合理配置
- 开发指南
- 常见问题

# 1. 下载安装
 - Windows / macOS / Linux / Nintendo Switch  
   参考 [项目首页](https://github.com/xfangfang/wiliwili) 说明下载安装即可 
 - Steam Deck  
   请参考：[#41](https://github.com/xfangfang/wiliwili/discussions/41)  
 - 树莓派  
   请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)  
 - 从包管理器安装  
   请参考：[#92](https://github.com/xfangfang/wiliwili/discussions/92)   
 - 测试版  
   可以从 [Github-Actions](https://github.com/xfangfang/wiliwili/actions/workflows/build.yaml) 下载自动构建的测试版客户端  
   如果不知道如何从 Github-Actions 下载软件，这里是 [教程](https://xfangfang.github.io/036)  
   也可以直接从这里下载（不保证一直可用）：[nightly.link](https://nightly.link/xfangfang/wiliwili/workflows/build.yaml/dev)

   测试版相较于 v1.0.1 更新内容
     - [修复] switch 修复最新DevkitA64环境编译错误
     - [修复] switch 修复开启缓存后高清视频可能出现花屏闪退的问题
     - [优化] switch 支持多手柄连接、支持单个手柄插在主机上使用
     - [新增] macOS 最低支持到 10.11，同时提供 Universal 版本的安装包
     - [新增] Windows/macOS 支持显示设备电量、网络状态等信息
     - 修复 某些情况下评论组件高度不正确 （六行文字 + 3张以上照片）
     - 修复 某些情况下SVG图片可能会显示成白色方块
     - 修复 动态页偶尔出现的无法加载的问题
     - 优化 过长的文字在裁剪时更加精确（一般是视频标题、分集标题）
     - 优化 软件闲置时降低刷新率，默认关闭（见第三节自定义帧数限制）
     - 优化 网络条件差时优化备份视频链接调用逻辑（减少 pcdn 出现的离奇问题）
     - 优化 高刷屏下页面滚动速度过快
     - 调整 未登录用户限制播放清晰度到 360P （跟随官方设定）
     - 新增 直播弹幕
     - 新增 更详细的直播分区
     - 新增 向外部设备进行 DLNA 投屏
     - 新增 接收 DLNA 投屏，入口：设置/实用工具/DLNA 投屏
     - 新增 支持播放器调节音频
     - 新增 开发者：支持将资源文件统一打包进应用（意味着可以构建出单一可执行文件应用来）
     - 新增 开发者：支持 OpenGL ES 2/3 (应该可以支持更多的 arm 设备)


# 2. 使用指南

PC端键盘快捷键：[#47](https://github.com/xfangfang/wiliwili/discussions/47)  

更多说明可以在应用内找到，入口在：设置 - 实用工具 - 使用教程

如果使用过程中遇到问题，如：黑屏、无法访问网络等，请查阅本文第五节。 

# 3. 合理配置
本节包含：
 - 自定义界面布局
 - 自定义手柄支持
 - 自定义字体/按键图标
 - 自定义PC端快捷键
 - 自定义播放器配置
 - 自定义着色器
 - 自定义硬解
 - 自定义视频源格式
 - 自定义帧数限制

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

## 自定义字体/按键图标
字体即为应用内使用的字体，设置自定义字体后会优先调用自定义字体包含的字形。  
按键图标是当开启底部提示栏时（默认开启），快捷键对应的图标，应用（非switch客户端）内置了 xbox、ps 和 键盘 三种自定义图标包，如果你不是很喜欢，也可以仿照这些图标自己绘制。  
请参考：[#38](https://github.com/xfangfang/wiliwili/discussions/38)

## 自定义PC端快捷键
目前软件内并不支持自定义快捷键，未来也没有计划做这样的支持，不过你可以通过微调代码来快速完成（何尝不是一种自定义）
请参考：https://github.com/xfangfang/wiliwili/issues/119

## 自定义播放器配置
  在配置目录新建 mpv.conf，其中写入 mpv 配置即可，配置内容可前往 [https://mpv.io](https://mpv.io) 查阅。  
  有一些配置指令会和应用内设置冲突导致无法使用，遇到这种情况请发布一个issue讨论。  
  
  例如：针对 switch 用户 为了提升播放性能或许可以配置如下内容：
```
# 可能会和部分自定义着色器冲突
fbo-format=rgba8
opengl-pbo=yes
```

## 自定义着色器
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
> Nintendo Switch 暂不支持硬解 [libnx#580](https://github.com/switchbrew/libnx/issues/580)

在 mpv 默认识别的硬解在你的设备上不起作用或效果不佳时，可以尝试自定义硬解。  
在自定义硬解前，可以先在设备上直接使用 mpv 调试清楚再修改。
请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)  
Linux用户同时参考：[#105](https://github.com/xfangfang/wiliwili/issues/105)

## 自定义视频源请求内容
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

## 自定义帧数限制
> 测试版功能，默认关闭

三个可以写入配置文件的自定义选项：
1. `limited_fps`  
  设置为 0 时，最大刷新帧数受显示器帧数限制。（默认）  
  设置为大于 0 的值，会在显示器刷新率的基础上限制最大刷新帧数到 `limited_fps`。  
2. `deactivated_time` 与 `deactivated_fps`  
  在应用无操作 `deactivated_time` 毫秒后，限制最大刷新帧数到 `deactivated_fps`  
  `deactivated_time` 设置为 0 关闭这个功能（默认值），单位 ms  
  `deactivated_fps` 默认值 5 单位 fps  


# 4. 开发指南
- Linux
- macOS
- Windows
- Nintendo Switch
- 树莓派及其他 OpenGL2.1设备
- 其他非 OpenGL 设备移植

特别需要注意的是，你需要按照 README 所说递归地拉取项目，否则在 library 目录下的第三方依赖均为空目录无法构建。若拉取项目是没有按照 README 所说方式拉取，可以运行：

```shell
git submodule init && git submodule update --recursive
pushd library/borealis/library/lib/extern/
git submodule init && git submodule update --recursive
popd
```

常规开发指南，请参考：[#开发](https://github.com/xfangfang/wiliwili#开发)

Linux开发的额外信息：[#89](https://github.com/xfangfang/wiliwili/discussions/89)

树莓派及其他 OpenGL2.1 设备，请参考：[#78](https://github.com/xfangfang/wiliwili/issues/78#issuecomment-1416719288)

其他非 OpenGL 设备，请参考：[#69](https://github.com/xfangfang/wiliwili/issues/69)

macOS 打包指南，请参考：[#151](https://github.com/xfangfang/wiliwili/discussions/151)

# 5. 常见问题

### switch 相册打开 wiliwili 大气层报错 2168-****
建议使用FAT32内存卡重做系统，或重新拷贝 wiliwili.nro 。  
2168 报错应该是cpu执行到了错误的指令导致的，说明当前执行的文件并不是可用的可执行文件。  
一般来说exFAT内存卡可能会遇到这个问题，因为switch系统本身对exFAT支持不佳，所以会存在随机的文件损坏。  
另，有用户反馈使用安卓手机解压复制到自己的内存卡中时出现过类似的问题，遇到相似的问题的朋友，可以使用PC重传试一试。  

### switch 启动黑屏
删除内存卡目录 config/wiliwili 重新进入。  
据我猜测，或许和exFat格式的系统固件有关，可以尝试重刷不带exFAT驱动的固件（这需要你的内存卡格式化为FAT32格式）

### switch 打开输入法报错
一般来说是系统问题，建议重做系统。  
有用户反馈：安装系统固件时选择只有 FAT32 驱动的安装方式后问题消失。（这需要你的内存卡格式化为FAT32格式）

### switch 播放器彩屏报错
在设置中关闭视频缓存。  
这个是mpv播放器在switch上的问题，开启缓存后在播放高清视频时偶尔会出现内存/显存不足，作者暂时没有找到办法.

### switch 用什么内存卡有区别吗
推荐 FAT32 内存卡，因为更稳定。  
exFAT 也可以正常使用，但是因为系统原因，可能会出现随机的小问题，严重者会导致卡内文件随机消失，所以为了自己的存档安全，还是赶紧换到FAT32。

### switch 支持什么系统版本
作者只会针对最新的系统固件 + 最新的大气层来测试。  
其他组合（系统版本11之后）大概率也可以正常运行，但是如果出现问题请不要反馈，优先选择更新到最新的大气层和系统。

### 如何直接从switch更新软件
推荐下载 [HB APP Store](https://github.com/fortheusers/hb-appstore)，这个应用商店提供了诸多来自 [appstore](https://switchbru.com/appstore) 的自制软件，用户可以直接使用它来下载或更新。

注意：应用商店会自动下载应用到 `switch/wiliwili/wiliwili.nro` ，但是如果你的设备中已经存在 `switch/wiliwili.nro` 那么wiliwili的桌面图标会优先打开后者。

### 我的switch会因为使用wiliwili而被ban吗
首先每台破解设备都有被ban的风险，使用这个软件需要自负风险。  
1. 大气层支持配置屏蔽序列号和内置host屏蔽任天堂服务器，如果你所使用的系统正确配置了这两项内容，那么被ban的可能很小
2. 自制桌面图标会虚拟一个游戏id，可能会被当成盗版游戏看待，如果没有配置上一条，同时安装了wiliwili的桌面图标，可能会被ban
3. 如果没有安装桌面图标，那么因为wiliwili而被ban的风险几乎为0。（这也是大家常说的ban盗版不ban破解）
4. 盗版游戏（桌面图标） + 没有正确配置大气层 + 联网 = 100%被ban

### 我的switch被ban了，可以使用wiliwili吗？
可以，ban机不能访问任天堂的网络服务，但还可以正常使用互联网。

### 打开应用显示 Network Error
- 检查系统时间，错误的系统时间（包括日期）会导致应用无法正常联网
- swtich 用户需要检查 DNS 和 IP 设置，保持默认设置，不要使用90 DNS等专为屏蔽设计的DNS服务器

### 无法播放视频
- 检查自己的DNS，有些DNS服务器无法解析B站视频链接
- 海外用户可能存在部分问题，因为作者测试不到各种情况，所以推荐到 [issues](https://github.com/xfangfang/wiliwili/issues) 详细反馈

### API错误
有可能是网络不好导致的，也可能是B站API变更导致的，可以到 [issues](https://github.com/xfangfang/wiliwili/issues) 详细反馈

### 无法点赞
使用最新版本扫码重新登录客户端。  
0.6.0 及之前的版本采用的登录方式在点赞时会被判定为没有权限，新版本使用了新的登录方式（新的方式可以在手机中查看到登录设备）

### 如何反馈问题
推荐到 [issues](https://github.com/xfangfang/wiliwili/issues) 详细反馈


[English](#English) | [简体中文](#简体中文)

---

## English

This page lists officially supported plugins and third-party plugins for MoeMusic.

> [!TIP]
> If you have developed a plugin and want to share it, please submit an issue to add it here.

> [!NOTE]
> How to install a plugin?
> * For "Standalone JAR": Put it into `{configdir}/moemusic/plugins`. 
>   - On Minecraft client or modded server (Fabric, Forge, Neoforged), it's `.minecraft/config/moemusic/plugins`
>   - On some Minecraft server or proxy that supports plugin (like spigot, paper and velocity), it's `plugins/moemusic/plugins` (yes it's nested)
>   - On any other platforms, it should be under the default config directory on your operation system (`%APPDATA%` on Windows, `~/Library/Application Support/` on macOS, `$XDG_CONFIG_HOME` on Linux) .
> * For "Minecraft Mod": Put it into `.minecraft/mod`. Your launcher may also provide ways to import custom mod jars. This kind of plugin *only* works on Minecraft.
> * For "Universal JAR": Both methods mentioned above will work. If you're a Minecraft player, it's recommended to install it as a mod, so you can benefit from your launcher and modloader's management and dependency resolution features. 

### Officially Supported Plugins

The following plugins are officially maintained by us:

| Plugin Name                  | Type          | Description                                                               | Platform         | Bootstrap Options | Download                                                                |
|:-----------------------------|:--------------|:--------------------------------------------------------------------------|------------------|:------------------|:------------------------------------------------------------------------|
| **Netease Cloud Music Lite** | Audio Source  | Adds Netease Cloud Music search and playback support.                     | *                | Universal JAR    | [GitHub](https://github.com/lolicode-org/MoeMusic-NCM-Lite-Source)      |
| **BiliBili**  | Audio Source  | Adds BiliBili search and playback support.   | *   | Universal JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-bilibili-source)   |
| **SoundCloud**  | Audio Source  | Adds SoundCloud search and playback support.   | *   | Universal JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-SoundCloud-Source)   |
| **Bandcamp**  | Audio Source  | Adds Bandcamp playback support.   | *   | Universal JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-Bandcamp-Source)   |
| **Plasmo Voice Ducking**     | Integration   | Duck MoeMusic playback while other players are talking with plasmo voice. | Minecraft        | Universal JAR    | [GitHub](https://github.com/lolicode-org/moemusic-plasmo-voice-ducking) |
| **NekoCompat**               | Compatibility | NekoMusic Client compatibility bridge for MoeMusic.                       | Minecraft Fabric | Mod               | [GitHub](https://github.com/lolicode-org/MoeMusic-NekoCompat)           |

### Third-Party Plugins

Below are plugins maintained by third-party developers:

| Plugin Name      | Type | Description                                       | Platform | Bootstrap Options | Author         | Repository & Download                |
|:-----------------|------|:--------------------------------------------------|----------|:------------------|:---------------|:-------------------------------------|
| *Example Plugin* |      | *An example description of what the plugin does.* | *        | *Universal JAR*  | *@example_dev* | *[GitHub Link](https://github.com/)* |

---

## 简体中文

本页面列出了 MoeMusic 官方支持的插件以及其他第三方插件。

> [!TIP]
> 如果您开发了插件并希望在此分享，欢迎提交 issue。

> [!NOTE]
> 如何安装插件？
> * 对于独立 JAR：将文件放在 `{配置目录}/moemusic/plugins` 里面。
>   - 对一般的 Minecraft 客户端或者模组服（Fabric，Forge，Neoforged），应当放在 `.minecraft/config/moemusic/plugins` 里。
>   - 对插件服或代理端（如 spigot, paper, velocity 等），应当放在 `plugins/moemusic/plugins` 里（注意嵌套）。
>   - 对其他平台，配置目录是你使用的操作系统默认用于存放配置的目录，例如在 Windows 上是 `%APPDATA%`，在 macOS 上是 `~/Library/Application Support/`，在 Linux 上是 `$XDG_CONFIG_HOME`。
> * 对于 Minecraft 模组：将文件放在 `.minecraft/mod` 里。你使用的启动器可能也支持直接导入模组 jar。这类插件只能用在 Minecraft 模组端。
> * 对于通用 JAR：上述的两种方式都可以。如果你要在 Minecraft 里使用，推荐将其作为模组安装，这样不仅更方便，而且你还可以享受到启动器和模组加载器提供的模组管理和依赖解析等功能。

### 官方插件

以下插件由 MoeMusic 开发者维护：

| 插件名称            | 类型 | 简介                                                         | 适用平台             | 加载方式   | 下载地址                                                                    |
|:----------------|:---|:-----------------------------------------------------------|:-----------------|:-------|:------------------------------------------------------------------------|
| **某云轻量版**    | 音源 | 提供某云音乐的搜索和播放支持。                                           | *                | 通用 JAR | [GitHub](https://github.com/lolicode-org/MoeMusic-NCM-Lite-Source)      |
| **哔哩哔哩**  | 音源  | 提供哔哩哔哩的搜索和播放支持。   | *   | 通用 JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-bilibili-source)   |
| **SoundCloud**  | 音源  | 提供 SoundCloud 的搜索和播放支持。   | *   | 通用 JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-SoundCloud-Source)   |
| **Bandcamp**  | 音源  | 提供 Bandcamp 的播放支持。   | *   | 通用 JAR   | [GitHub](https://github.com/lolicode-org/MoeMusic-Bandcamp-Source)   |
| **Plasmo 语音避让** | 集成 | 在其他玩家使用 Plasmo 语音聊天时自动降低 MoeMusic 音量。                      | Minecraft        | 通用 JAR | [GitHub](https://github.com/lolicode-org/moemusic-plasmo-voice-ducking) |
| **NekoCompat**  | 兼容 | NekoMusic 客户端兼容桥接插件，使 NekoMusic Client 能在 MoeMusic 服务端下使用。 | Minecraft Fabric | 模组     | [GitHub](https://github.com/lolicode-org/MoeMusic-NekoCompat)           |

### 第三方插件

以下是第三方开发者创作的插件：

| 插件名称   | 类型 | 简介               | 适用平台 | 加载方式     | 作者             | 仓库与下载地址                           |
|:-------|:---|:-----------------|:-----|:---------|:---------------|:----------------------------------|
| *示例插件* |    | *一个关于插件功能的示例描述。* | *    | *通用 JAR* | *@example_dev* | *[GitHub 链接](https://github.com)* |

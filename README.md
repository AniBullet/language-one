<a id="readme-top"></a>

<div align="center">

# LanguageOne

**虚幻引擎编辑器语言切换与资产翻译工具**<br>
Unreal Engine Editor Language & Asset Translation Tool

[![Release](https://img.shields.io/github/v/release/AniBullet/language-one?label=release&logo=github)](https://github.com/AniBullet/language-one/releases/latest)
[![Fab](https://img.shields.io/badge/Fab-download-0078F2?logo=epicgames)](https://fab.com/s/dc840febb323)
[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.1%2B-313131?logo=unrealengine)](https://www.unrealengine.com/)
[![License](https://img.shields.io/github/license/AniBullet/language-one)](#许可与声明)

[**Fab 下载**](https://fab.com/s/dc840febb323) | [**GitHub 下载**](https://github.com/AniBullet/language-one/releases/latest) | [**使用指南**](docs/翻译功能使用说明.md) | [**更新日志**](https://github.com/AniBullet/language-one/releases) | [English](#english)

</div>

一键切换 UE 编辑器语言，免费翻译蓝图注释和资产文本。

## 功能

| 功能 | 说明 | 快捷键 |
|:---|:---|:---:|
| 语言切换 | 11 种语言双向切换 | <kbd>Alt</kbd> + <kbd>Q</kbd> |
| 注释翻译 | 免费翻译蓝图注释 | <kbd>Alt</kbd> + <kbd>E</kbd> |
| 资产翻译 | 在面板里翻译资产中的文本，逐条查看结果 | 工具菜单 / 右键 |

- **支持语言**：中文（简/繁）、英语、日语、韩语、德语、法语、西班牙语、俄语、葡萄牙语、意大利语
- **翻译服务**：微软 Bing（推荐）、腾讯交互翻译、谷歌翻译、MyMemory、百度 API、Google API，失败时自动换线

## 安装

从 [Fab](https://fab.com/s/dc840febb323) 或 [GitHub Releases](https://github.com/AniBullet/language-one/releases/latest) 下载，启用插件后重启编辑器。

## 使用

- <kbd>Alt</kbd> + <kbd>Q</kbd>：在 **语言 A** 和 **语言 B** 之间切换
- <kbd>Alt</kbd> + <kbd>E</kbd>：翻译 / 还原蓝图注释（选中的节点，没选中就是整张图）
- **资产翻译**：`工具 > 资产翻译`，或在内容浏览器里右键资产。支持 String Table、Data Table、蓝图、控件蓝图
- **设置**：`编辑 > 编辑器偏好设置 > 插件 > LanguageOne`。设置和密钥只存在本机，不进项目和版本控制

完整说明见 [翻译功能使用说明](docs/翻译功能使用说明.md)。

## 截图

<table>
<tr>
<td align="center" width="50%"><img src="Preview/1启用.png" width="400" alt="启用插件"><br><sub>启用插件</sub></td>
<td align="center" width="50%"><img src="Preview/2按钮.png" width="400" alt="翻译按钮"><br><sub>翻译按钮</sub></td>
</tr>
</table>
<table>
<tr>
<td align="center" width="33%"><img src="Preview/3蓝图翻译.png" width="260" alt="蓝图翻译"><br><sub>蓝图翻译</sub></td>
<td align="center" width="33%"><img src="Preview/4资产翻译面板.png" width="260" alt="资产翻译面板"><br><sub>资产翻译面板</sub></td>
<td align="center" width="33%"><img src="Preview/5设置界面.png" width="260" alt="设置界面"><br><sub>设置界面</sub></td>
</tr>
</table>

## 更新与反馈

改动见 [GitHub Releases](https://github.com/AniBullet/language-one/releases)；问题和建议提交 [Issues](https://github.com/AniBullet/language-one/issues)，欢迎 PR。

## English

Switch the Unreal Editor language in one keystroke, and translate blueprint comments and asset text for free.

| Feature | Description | Shortcut |
|:---|:---|:---:|
| Language Switch | Toggle between 11 languages | <kbd>Alt</kbd> + <kbd>Q</kbd> |
| Comment Translation | Free blueprint comment translation | <kbd>Alt</kbd> + <kbd>E</kbd> |
| Asset Translation | Translate asset text in a panel and review each result | Tools menu / right-click |

- **Languages**: Chinese (Simplified / Traditional), English, Japanese, Korean, German, French, Spanish, Russian, Portuguese, Italian
- **Translation services**: Microsoft Bing (recommended), Tencent TranSmart, Google Translate, MyMemory, Baidu API, Google API, with automatic fallback

**Install**: download from [Fab](https://fab.com/s/dc840febb323) or [GitHub Releases](https://github.com/AniBullet/language-one/releases/latest), enable the plugin and restart the editor.

**Usage**

- <kbd>Alt</kbd> + <kbd>Q</kbd>: toggle between **Language A** and **Language B**
- <kbd>Alt</kbd> + <kbd>E</kbd>: translate / restore blueprint comments (selected nodes, or the whole graph)
- **Asset Translation**: `Tools > Asset Translation`, or right-click assets in the Content Browser. Supports String Table, Data Table, Blueprint and Widget Blueprint
- **Settings**: `Edit > Editor Preferences > Plugins > LanguageOne`. Settings and API keys stay on your machine, never in the project or source control

See the [Full Guide](docs/TRANSLATION_GUIDE.md) for details.

## 许可与声明

- 代码以 [MIT License](LICENSE) 授权
- 插件使用 AI 辅助编写，主要用于个人学习和交流
- This plugin is AI-assisted and created for personal learning purposes.

---

<sub>© Bullet.S · [X / Twitter](https://x.com/aniBulletCom) · [回到顶部](#readme-top)</sub>

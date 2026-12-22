# foobar2000 v2.26.4 X64 / X86 Binbin Music Studio 汉化版

> 基于 **foobar2000 v2.26.4 官方原版（64 位 / 32 位）**制作，安装向导界面、汉化说明页与组件选择交互参考 **Asion** 作者历代 foobar2000 汉化版。

## 下载

| 版本 | 安装包文件名 | GitHub Release 附件名 | 大小 | SHA-256 |
| --- | --- | --- | --- | --- |
| 64 位（x64） | `foobar2000_v2.26.4_X64_CN_Binbin Music Studio.exe` | `foobar2000_v2.26.4_X64_CN_Binbin.Music.Studio.exe` | 34,420,365 字节（约 32.8 MB） | `5F0327716F7C8884653D3516676CAD743968F80D69C08972D5EC0E4ED80F1AF0` |
| 32 位（x86） | `foobar2000_v2.26.4_X86_CN_Binbin Music Studio.exe` | `foobar2000_v2.26.4_X86_CN_Binbin.Music.Studio.exe` | 23,507,025 字节（约 22.4 MB） | `CB63AA34CA4CB5C87FDC6302064CDBA69DAADADC5EE2B5D4959E989E0E35EC0C` |

- 发布页：[GitHub Releases](../../releases)
- 说明：GitHub Release 会自动规范附件名中的空格与中文，附件与本地原名文件内容一致；64 位与 32 位使用独立安装目录与组件目录，可按需选择下载，也支持并存安装。

> 下载后建议先校验 SHA-256，再运行安装程序。

## 版本说明

- 基于 foobar2000 v2.26.4 官方原版（x64 / x86）完整汉化。
- 安装向导参考 Asion 汉化版的界面布局、文案与组件选择方式，保留“完整安装 / 标准安装 / 最小安装 / 自定义”组件选择体验；组件选择页默认选中“完整安装”，安装器默认不勾选“标准模式”（即默认便携模式，配置保存在播放器自身目录），点击文字或取消勾选会自动切换到“自定义”，手动勾选对应组件组合会自动切换到对应的安装模式。
- 提供常用音频格式关联设置工具，可在“参数选项 → 外壳交互”或安装完成页打开，支持设置默认操作与清理关联；应用或清理关联时都会先弹出确认提示，操作过程中不会自动退出或关闭 foobar2000，完成后请手动关闭并重新启动 foobar2000 使设置生效。
- 32 位版本使用与 x86 架构匹配的 32 位核心程序及第三方插件（兼容 Asion 32 位汉化版的组件方案），64 位版本使用 x64 组件。
- 32 位版本已进一步补全汉化：修复主菜单“文件”及文件菜单中文被截断的问题，汉化“默认用户界面”及内置第三方组件显示名称，菜单与对话框中文显示更完整；DSD / SACD / ASIO+DSD 插件偏好设置页已改为中文，输出设备“主声音驱动程序 [独占]”后缀正常显示，“外壳交互 → 打开关联设置”可正常启动关联设置工具，新建播放列表默认名称显示为“新建播放列表”，播放菜单“下一首”显示为中文；同时修复启动时误弹关联设置的问题（仅点击“打开关联设置”链接时启动关联设置工具）。本次继续补全残留英文：播放列表列头“持续时间 / 合计大小”、偏好设置“过滤器”、专辑封面标签“艺术家”、自定义分栏“对齐方式”、可视化菜单“示波仪”，以及“加入 foobar2000 列表”、文件类型筛选、标签移除、写入标签、音频与系统信息等界面文案；修复 32 位版关联设置在点击“应用关联”时提示“内部默认应用组件缺失”的问题。
- 可选安装 10 个常用第三方插件（见下方清单）。
- 原版更新说明：<http://www.foobar2000.org/changelog>

## 汉化说明与致谢：参考 Asion 汉化版

本汉化版的安装界面、汉化说明页结构、组件选择页交互与整体用词，参考了 **Asion** 作者此前发布的 foobar2000 汉化版。Asion 长期维护 foobar2000 简体中文汉化版，在界面汉化、安装向导和组件选择体验上为中文用户打下了很好的基础，本项目的安装界面与交互设计从中受益良多，在此向 Asion 致以诚挚感谢。

- Asion 博客：<https://www.cnblogs.com/asionwu>
- Asion 汉化版文章：<https://www.cnblogs.com/asionwu/tag/%E6%B1%89%E5%8C%96%E7%89%88/>

> 本汉化版为非官方作品，与 Asion 本人、foobar2000 官方均无隶属或授权关系。

## 第三方插件清单与作者

以下插件均为**可选安装**，版权归各自作者所有，遵循各自的开源或许可协议。32 位版本安装对应 32 位插件，64 位版本安装对应 64 位插件。感谢所有插件作者为 foobar2000 生态做出的贡献。

| 组件 | 名称 | 作者 | 主页 / 发布地址 |
| --- | --- | --- | --- |
| `foo_input_tta` | TTA Audio Decoder（TTA 解码器） | **Case**（基于 Aleksander Djuric 原版改进） | [官方组件页](https://www.foobar2000.org/components/view/foo_input_tta) · [作者主页](https://foobar.hyv.fi/?view=foo_input_tta) |
| `foo_input_tak` | TAK Decoder（TAK 解码器） | **Case** | [官方组件页](https://www.foobar2000.org/components/view/foo_input_tak) · [作者主页](https://foobar.hyv.fi/?view=foo_input_tak) |
| `foo_input_sacd` | SACD Decoder（SACD 解码器） | **Maxim V. Anisiutkin** | [SourceForge](https://sourceforge.net/projects/sacddecoder/files/foo_input_sacd/) |
| `foo_input_dvda` | DVD-Audio Decoder and Watermark Detector（DVD-Audio 解码器） | **Maxim V. Anisiutkin** | [SourceForge](https://sourceforge.net/projects/dvdadecoder/files/foo_input_dvda/) |
| `foo_uie_eslyric` | ESLyric（歌词插件） | **ohyeah / ESLyric** | [GitHub](https://github.com/ESLyric/release) |
| `foo_playcount` | Playback Statistics（播放统计信息） | **Peter (Peter Pawlowski)** | [官方组件页](https://www.foobar2000.org/components/view/foo_playcount) |
| `foo_out_asio` | ASIO Output（ASIO 输出） | **Peter (Peter Pawlowski)** | [官方组件页](https://www.foobar2000.org/components/view/foo_out_asio) |
| `foo_out_asio+dsd` | ASIO+DSD Output（ASIO+DSD 输出） | **Maxim V. Anisiutkin** | [SourceForge](https://sourceforge.net/projects/sacddecoder/files/foo_out_asio%2Bdsd/) |
| `foo_dsd_converter` | DSD Converter（DSD 转换器） | **Maxim V. Anisiutkin** | [SourceForge](https://sourceforge.net/projects/sacddecoder/files/foo_dsd_converter/) |
| `foo_dsd_processor` | DSD Processor（DSD 处理器） | **Maxim V. Anisiutkin** | [SourceForge](https://sourceforge.net/projects/sacddecoder/files/foo_dsd_processor/) |

## 致谢

- 感谢 **Asion** 作者此前在 foobar2000 汉化版上的长期投入与积累，本汉化版的安装界面、交互设计与 32 位组件方案参考了其作品。
- 感谢 **foobar2000 官方**及 **Peter Pawlowski** 带来这款优秀的音频播放器。
- 感谢 **Maxim V. Anisiutkin**、**Case**、**ohyeah / ESLyric** 等所有第三方插件作者与上游项目贡献者。
- 感谢测试、反馈汉化问题与提出建议的每一位用户。

## 免责声明

1. 本汉化版为个人爱好者制作的非官方汉化整合版本，与原软件开发商、**Asion** 作者均无隶属或授权关系。
2. 原软件及第三方插件的版权归各自作者所有；本汉化作者仅对汉化文本与安装封装部分享有相应权利。
3. 本汉化作品免费发布，仅供学习、测试与个人交流使用，**禁止用于任何商业或盈利活动**；请勿删除或修改汉化说明以保证完整性。
4. 使用本安装包所产生的风险由使用者自行承担。安装前请自行备份 foobar2000 配置与重要数据；因使用或无法使用本软件造成的任何直接或间接损失，汉化作者不承担责任。
5. 第三方插件遵循各自许可协议，若相关权利人认为本整合包存在不当之处，请通过项目 Issues 联系，将及时处理。

## 问题反馈

- GitHub Issues：<https://github.com/Binbin-Music-Studio/foobar2000-Binbin-Music-Studio/issues>
- 发布网址：<https://github.com/Binbin-Music-Studio>
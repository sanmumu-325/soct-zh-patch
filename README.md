# 《彩影之塔》(Shadows of Chroma Tower Playtest) 无损外挂汉化补丁

> **免费声明**：本汉化补丁完全免费发布，严禁任何形式的倒卖、付费群/收费网盘搬运及去署名二次打包。若你是付费购买获得的，请立即申请退款并举报商家！
>
> - **作者**：小黑盒 **三木木**（ID: `7815174`） / B站 **sanmumu333**（UID: `226813496`）
> - **官方发布仓库**：https://github.com/sanmumu-325/soct-zh-patch
> - **许可协议**：[CC BY-NC-ND 4.0](./LICENSE)（署名-非商业性使用-禁止演绎）

面向 Unreal Engine 5.8《Shadows of Chroma Tower Playtest》（Steam AppID `3121590`）的无损外挂双层简体中文汉化补丁。

## 特性
- **零侵入无损外挂**：不修改原 `.exe` 与原 `ChromaTower-WindowsClient.pak/.ucas/.utoc`，通过 UE5 `~mods` 优先级挂载，支持 1 秒原地切回英文或彻底卸载还原。
- **双层完整翻译**：
  - Layer 1：100% 覆盖 `Game.locres` 全部 5,397 条可译文本（界面、技能树、装备词条、任务板、采集、剧情与新手引导），并注册原生 `zh-Hans` 区域以激活 UE5 ICU 中文自动折行。
  - Layer 2：精准覆盖加载界面配置（`DefaultGame.ini`）。
- **轻量子集中文字体**：基于 OFL 1.1 开源思源宋体 + 思源黑体，实例化为静态 TrueType 并子集化覆盖全词典 + GB2312 一级汉字（4,500+ 码位），彻底杜绝方块字。
- **模块化共存**：核心词典、Layer 2 配置、中文字体三模块独立拆分，安装顺序无关、互不覆盖。
- **防呆安装与多线路自动更新**：支持三层自动寻路、多热修 SHA-256 白名单、GitHub 直连 / Releases / jsDelivr CDN / 公益代理低速自动切线及下载后强校验。

## 玩家安装方法
1. 前往本仓库 [Releases](https://github.com/sanmumu-325/soct-zh-patch/releases/latest) 免费下载最新版 `soct-zh-patch-v*.zip`。
2. **完整解压缩**到独立文件夹（请勿在压缩包内直接双击）。
3. 双击运行 `安装与管理汉化.cmd`，按提示输入 `1` 即可完成无损安装。
4. 后续检查更新可直接双击 `检查更新.cmd`。

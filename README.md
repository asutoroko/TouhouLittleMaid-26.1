<div align="center">

<img src="src/main/resources/logo.png" alt="Touhou Little Maid Logo" width="240" />

# Touhou Little Maid（车万女仆）— Minecraft 26.1

**东方 Project 主题的 Minecraft 女仆模组 · NeoForge 26.1.2 移植与开发分支**

[![Minecraft](https://img.shields.io/badge/Minecraft-26.1.2-62B47A?style=flat-square)](https://www.minecraft.net/)
[![NeoForge](https://img.shields.io/badge/NeoForge-26.1.2.87-E07A5F?style=flat-square)](https://neoforged.net/)
[![Java](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square)](https://adoptium.net/)
[![Code License](https://img.shields.io/badge/Code-MIT-blue?style=flat-square)](LICENSE)
[![Assets License](https://img.shields.io/badge/Assets-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[官方文档 Wiki](https://tlmwiki.cfpa.team/) · [主仓库](https://github.com/TartaricAcid/TouhouLittleMaid) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/touhou-little-maid) · [Modrinth](https://modrinth.com/mod/touhou-little-maid) · [MC 百科](https://www.mcmod.cn/class/1388.html) · [Discord](https://discord.gg/re4xQtb)

</div>

---

## 简介

**Touhou Little Maid（车万女仆）** 是一款受经典模组 *LittleMaidReengaged* 启发、以东方 Project 为主题的 Minecraft 模组。玩家可以通过祭坛召唤并驯服女仆，协助完成战斗、农耕、畜牧、钓鱼、日常杂务与休闲互动，同时支持高度自由的模型、动画、音效与 AI 语音对话扩展。

本仓库是 **Minecraft 26.1.2（NeoForge）** 版本的适配与开发分支（版本号 `2.0.0-neoforge+mc26.1.2`）。

---

## 核心特性

- **丰富的女仆任务系统**
  - **战斗**：近战攻击、弓箭射击、弩射击、三叉戟投掷、东方风格弹幕攻击。
  - **农耕与采集**：常规作物耕作、瓜果、甘蔗、可可豆、除草、钓鱼、采集蜂蜜、铲雪。
  - **畜牧与生活**：喂食动物、喂食主人、挤奶、剪羊毛、插火把、灭火、棋牌小游戏等。
- **自定义模型与音效包**
  - 支持 Minecraft 基岩版实体模型格式与 GeckoLib / Molang 动画驱动。
  - 支持游戏内热加载自定义女仆模型包、坐垫模型包与音效包（内置 Opus / MP3 解码支持）。
- **AI 对话与语音交互**
  - 内置 `ai/` 模块，支持接入 **LLM（大语言模型）**、**STT（语音识别）**、**TTS（语音合成）** 以及 **Function Calling** 工具调用，让女仆具备自然语言对话与指令执行能力。
- **模组软兼容（可选联动）**
  - 模组核心仅强依赖 Minecraft 与 NeoForge，同时内置对以下模组的可选兼容：
    - JEI、Jade、Patchouli（帕秋莉手册）、Cloth Config
    - Curios、Sophisticated Backpacks（精妙背包）、Aquaculture 2
    - Inventory Profiles Next、Sodium / Iris 等
- **开发者扩展支持**
  - 提供 `ILittleMaid` 扩展接口与 `@MaidManagerDef` 编译期代码生成模块（`modules/maid-manager-codegen`），方便开发附属模组与自定义任务。

---

## 环境要求

| 项目 | 要求 |
| :--- | :--- |
| Minecraft | `26.1.2` |
| Mod Loader | NeoForge `26.1.2.87`（范围 `[21,)`） |
| JDK（主项目） | Java **25** |
| JDK（代码生成子模块） | Java **21**（`settings.gradle` 已启用 Foojay Toolchain 自动解析） |

---

## 快速构建与开发

项目使用 Gradle Wrapper 构建，根目录执行以下命令即可：

```powershell
# Windows (PowerShell / CMD)
.\gradlew.bat build            # 编译、检查并打包（产物通过 shadowJar 生成）
.\gradlew.bat assemble         # 仅打包分发用 JAR
.\gradlew.bat runClient        # 启动客户端调试
.\gradlew.bat runServer        # 启动服务端调试
.\gradlew.bat runData          # 运行数据生成（输出至 src/generated/resources）
.\gradlew.bat :maid-manager-codegen:build  # 单独构建注解处理器子模块
```

```bash
# Linux / macOS
./gradlew build
./gradlew runClient
```

### 开发注意事项

- **注解生成代码**：`MaidManagers`、`MaidManagerBootstrap`、`MaidManagerHost` 由 `:maid-manager-codegen` 在编译期生成至 `build/generated/sources/annotationProcessor/java/main`。如 IDE 提示找不到这些类，请先执行 `compileJava` 或 `build`，不要手动创建。
- **数据生成资源**：`src/generated/resources/` 为 `runData` 自动生成目录，除明确需要外请避免手动修改其中的文件。
- **打包依赖**：普通 `jar` 任务已禁用，`assemble` 依赖 `shadowJar`；仅 `mcLib` 配置下的依赖会被打包并重定向（relocate）进最终 JAR，请勿随意将额外库加入 `mcLib`。
- **代码架构说明**：更多目录结构与开发约定可参阅仓库内的 [AGENTS.md](AGENTS.md)。

---

## 项目结构

```text
TouhouLittleMaid-26.1/
├── modules/
│   └── maid-manager-codegen/    # @MaidManagerDef 注解处理器子项目 (Java 21)
├── patches/                     # 版本迁移补丁
├── src/
│   ├── main/java/com/github/tartaricacid/touhoulittlemaid/
│   │   ├── ai/                  # LLM / STT / TTS / Function Calling
│   │   ├── api/                 # 面向附属模组的公开 API
│   │   ├── block/ & blockentity/# 方块与方块实体
│   │   ├── client/              # 客户端渲染、GUI、模型加载与按键事件
│   │   ├── compat/              # 第三方模组软兼容
│   │   ├── datagen/ & datapack/ # 数据生成与数据包热重载
│   │   ├── entity/              # 女仆实体、AI 行为与任务系统
│   │   ├── init/                # DeferredRegister 注册与事件引导
│   │   ├── item/ & inventory/   # 物品、容器与菜单
│   │   ├── mixin/               # Mixin 与 Accessor
│   │   └── network/             # NeoForge 网络数据包注册与处理
│   ├── main/resources/          # 手写资源、Mixin 配置、AT 与 mods.toml
│   └── generated/resources/     # runData 自动生成的资源
├── build.gradle
├── gradle.properties
└── settings.gradle
```

---

## 参与贡献

欢迎通过 Issue 和 Pull Request 参与协助开发！

1. 点击页面右上角 **Fork** 将本仓库复刻到你的账号下。
2. 从 `master` 创建新的功能或修复分支（例如 `git checkout -b fix/your-fix`）。
3. 提交代码前，请尽量运行 `.\gradlew.bat build` 并在客户端中测试改动。
4. 推送分支后向本仓库发起 **Pull Request**，并在描述中说明改动背景与验证情况。

---

## 许可证与致谢

- **源代码**：采用 [MIT License](LICENSE) 开源许可。
- **美术、模型与音频资源**：采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可协议。
- **主要作者**：TartaricAcid, Snownee, Succinum, Pajinyi, Zhi_Ban, CrystalizedSun, Foky, ZeniCrow, Paulzzh, Yuriscat, Lappland162。
- **特别鸣谢**：Verclene（LittleMaidReengaged 原作者）、ZUN（东方 Project 原作者）。

# Custom Fonts From Folder

[English](README.en.md) | 简体中文


基于 [nmkj-io/rw-customfonts](https://github.com/nmkj-io/rw-customfonts) 修改的
RimWorld 字体 mod。

## AI 生成声明 / AI Disclosure

本 mod 的代码与文案主要由 AI 生成，并在原项目基础上由人工审阅、修改和整理。
This mod's code and texts were primarily AI-generated, based on the original
project, with human review and modification.

## 字体 / Fonts

内置字体位于 `fonts/`，版权归其原作者所有：

- Noto Sans — SIL Open Font License 1.1
- Noto Sans CJK — SIL Open Font License 1.1
- Sarasa Fixed SC Nerd Font — Sarasa Gothic 使用 SIL OFL 1.1，Nerd Fonts
  附加字形来自 Nerd Fonts 项目

完整版权声明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)，
SIL OFL 1.1 全文见 [`fonts/OFL.txt`](fonts/OFL.txt)。

## 添加字体

将 `.ttf`、`.otf` 或 `.ttc` 放进 `fonts/`，可以使用子目录。在 Mod 根目录生成字体包，然后在游戏中打开 **选项 → Mod 设置 → Custom Fonts From Folder**，点击 **重新扫描字体**。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install UnityPy fonttools
.venv/bin/python tools/build_font_bundles.py --no-install
```

打包器会检查源字体、模板和已有字体包。首次运行会更新旧版校验记录，损坏的字体包会自动重建。随 Mod 提供的字体包可以直接使用。

## 从源码构建

使用 .NET 10 SDK，从 Mod 根目录运行。将 `RimWorldDir` 换成游戏安装目录，并用对应游戏版本的 Harmony DLL。

```sh
dotnet build Source/CustomFontsFromFolder -c Release \
  -p:RimWorldDir="/path/to/RimWorld" \
  -p:HarmonyDll="/path/to/Harmony/1.7/Assemblies/0Harmony.dll"
```

项目通过 `UnityStubs.dll` 识别 1.7，也可以用 `-p:RimWorldVersion=1.6` 或 `1.7` 显式指定。构建 1.6 时，可以用 `-p:RimWorldManaged="/path/to/Managed"` 覆盖默认的 Linux `Managed` 路径。DLL 输出到对应版本的 `Assemblies/`。

## 许可 / License

- Mod 代码：MIT License（见 `LICENSE`）。原始实现版权归 Namekuji，
  修改部分版权归 NeedtoPratice。
- 字体文件：按各自的 SIL Open Font License 1.1 分发，不属于 mod 的 MIT License。

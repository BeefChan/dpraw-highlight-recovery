# DPRAW 高光恢复

**从一张佳能 Dual Pixel RAW 恢复主帧白切处的高光细节。** 拖入拍摄时已启用双像素 RAW 的 CR2 或 CR3，点击 **合成高光**。程序自动提取主帧和暗帧，默认以固定 **2×** 处理，输出供后续显影的 16 位 Bayer DNG。

## Windows 快速开始

1. 在 [GitHub Releases](https://github.com/BeefChan/dpraw-highlight-recovery/releases) 中找到 `v1.0.1`，下载并完整解压 `DPRAW-Highlight-Recovery-1.0.1-windows-x64-portable.zip`，双击解压后的 `DPRAW-Highlight-Recovery-1.0.1.exe`。使用时保留旁边的 `_internal` 文件夹。
2. 拖入一张佳能双核 `.CR2` 或 `.CR3`，也可以点 **选择 RAW**。
3. 点击 **合成高光**。默认在原片所在目录生成 `原文件名-recovered.dng` 和同名 JSON 报告。可以先指定 **输出文件夹**，遇到同名文件时程序会自动编号。
4. 在界面上切换 **主帧**、**恢复结果** 和 **差异**，用 **放大高光** 查看同一局部。需要在 Lightroom 对比时，导入新 DNG，并给两张图应用相同的显影设置与曝光调整。

**高级设置**可改融合模式、输出格式、白切阈值或对齐，并保存诊断遮罩。桌面界面采用 Material Design 3 深色样式，**关于** 提供版本号、作者、项目仓库链接及恢复说明。

## 能恢复多少

双核 RAW 的主帧记录两个子像素的合并信号，暗帧记录一组子像素的信号。主帧达到或超过 ADC（模数转换器）或读出链满量程而白切、同位置的暗帧仍有有效测量时，程序把暗帧换算到主帧尺度，用两帧均未饱和的边缘样本校正局部亮度差，并分别处理亮度和色度的过渡。

**约 1 EV 是暗帧有效余量接近 2× 时的上限。这个流程不提升传感器的物理动态范围。** 两帧在同一位置都饱和时，该位置计为不可恢复。原生 Bayer DNG 为避免强烈伪色，可能对这类区域进行颜色补值，补值会单独计数。

## 输出格式

| 格式 | 用途 |
| --- | --- |
| **DNG** | 桌面默认。原生 CR2/CR3 输出保留 Bayer 排列、拍摄白平衡、缩略图和可读的拍摄 EXIF、GPS、焦距及 Canon MakerNote。相机色彩矩阵和镜头校正的可用性取决于素材与拟合结果。 |
| **TIFF** | 16 位线性输出，适合继续处理像素数据。命令行未指定输出格式时默认使用 TIFF。 |
| **EXR** | 使用 `--mode hdr` 写出 32 位浮点高光，供后续色调映射。 |

原生 DNG 会通过 `BaselineExposure` 记录为保留白点以上高光而使用的整体线性缩放。镜头拟合通过验证时，会写入 `WarpRectilinear` 指令，记录畸变及可估计的倍率色差。不同显影软件对 DNG 的渲染可能不同。

## 源码安装与命令行

下面以 Windows PowerShell 为例，从项目根目录运行。原生 DPRAW 解码依赖 rawpy 0.28+ 和 LibRaw，建议使用 **Python 3.11 或更新版本**。仅处理已拆分的线性图像时可省略 `native`，仅使用 CLI 时可省略 `gui`。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[gui,native,test]"
python -m dpraw_recover.gui
```

```powershell
# 单张原生 DPRAW → DNG，使用默认固定 2×
python -m dpraw_recover IMG_0123.CR3 -o IMG_0123-recovered.dng --report IMG_0123-report.json

# 单张原生 DPRAW → 浮点 EXR
python -m dpraw_recover IMG_0123.CR3 --mode hdr -o IMG_0123-recovered.exr

# 查看全部参数
python -m dpraw_recover --help
```

### 使用 DPRSplit 拆分的文件

原生解码无法读取辅助帧时，可用 [DPRSplit](https://www.fastrawviewer.com/DPRSplit) 的 **Extract both frames** 导出两个 DNG。在 `-1/-2` 命名下，将 `-1.dng` 作为主帧，`-2.dng` 作为暗帧。采用其他命名设置时，以拆分工具标记的帧类型为准。[DPRSplit 用户手册](https://updates.fastrawviewer.com/data/DPRSplit/DPRSplit-Manual-ENG.pdf)

两张图需来自同一次拍摄，使用相同的有效尺寸、方向和采样布局。若改用 TIFF，请导出线性数据并关闭伽马、自动曝光、色调曲线和高光重建。

```powershell
python -m dpraw_recover IMG_0123-1.dng IMG_0123-2.dng -o recovered.dng --report report.json
python -m dpraw_recover main.tiff dark.tiff -o recovered.tiff --ratio auto --debug-masks masks
```

`--ratio auto` 从未饱和的对应像素拟合倍率，默认倍率仍是 2×。主、暗帧默认饱和阈值分别为各自白电平的 `0.98` 和 `0.995`。可用 `--clip-threshold`、`--dark-clip-threshold` 调整阈值，用 `--no-align` 关闭局部 ECC 对齐。若线性 TIFF 的白电平低于容器满量程，可用 `--main-white-level` 和 `--dark-white-level` 指定实际码值。

## 诊断与限制

`--report` 记录实际倍率、白切与恢复计数、不可恢复采样、对齐、镜头校正、耗时及峰值内存。`--debug-masks` 生成主帧白切遮罩 `clip_mask.png`、暗帧有效区域 `valid_mask.png` 和融合权重 `blend_weights.png`。原生 DNG 报告中的 `dng_linear_scale` 可将归一化输出换回主帧尺度。

- 原生输入需要拍摄时启用双像素 RAW。实际兼容性取决于相机、压缩模式和 LibRaw。项目使用 rawpy/LibRaw 读取双帧。
- CR3 白电平明显异常时，程序先检查顶部和左侧的遮光区，排除异常亮条、平坦行列和离群像素。两侧估计一致时才采用该黑电平。
- 局部对齐只能修正小平移。运动、明显视差以及两帧都饱和时，可能出现残余色差、重影或局部颜色补值；画面出现此类现象时可对照差异视图和报告。
- 源 DNG 的部分 Opcode、逐行或逐列黑电平校准和某些压缩方式超出当前实现范围。Lightroom 的具体显影效果取决于其配置文件与处理设置。
- 派生 DNG 可能继承原片 GPS 和其他拍摄元数据。公开分享前应检查这些字段。

已在 Canon PowerShot V1 的原生 CR3 上验证 1.0.0 的桌面流程、DNG 回读与预览切换。开发期间也以 EOS 5D Mark IV、EOS R 和 EOS R6 Mark II 的样片验证过相应的提取或导出路径，范围以手里的具体样片为准。

## 测试与构建

```powershell
python -m pytest -q
python scripts/generate_test_data.py examples/output/fixtures --case all
python -m dpraw_recover examples/output/fixtures/normal/main.tiff examples/output/fixtures/normal/dark.tiff -o examples/output/fixtures/normal/recovered.tiff --report examples/output/fixtures/normal/report.json
```

合成用例覆盖正常恢复、暗帧饱和和主帧无白切，并生成浮点地面真值 `truth.tiff`。要跑 6000×4000 压测，可在生成脚本上指定 `--case normal --width 6000 --height 4000 --rgb`，再用命令行处理生成的两张 TIFF，从报告的 `elapsed_seconds` 和 `peak_rss_bytes` 读取结果。开发期间一次 Windows 测试（开启对齐与遮罩输出）记录了 **7.68 秒、1,288 MiB**，具体结果随硬件及输入变化。

```powershell
python -m pip install -e ".[gui,native,build]"
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1
```

上述脚本生成供本地使用的单文件 EXE，位于 `dist/`。Windows 便携包与对应第三方源码包的发布说明见 [GITHUB-PUBLISH.md](GITHUB-PUBLISH.md)。

融合与对齐位于 [recovery.py](dpraw_recover/recovery.py) 和 [alignment.py](dpraw_recover/alignment.py)，原生提取与 DNG 读写位于 [native.py](dpraw_recover/native.py) 和 [image_io.py](dpraw_recover/image_io.py)。[pipeline.py](dpraw_recover/pipeline.py) 由桌面与命令行共用。

## 许可

**原作者为 BeefChan。** 项目源码及 Windows EXE 仅限非商业用途，允许修改和免费再分发。分发原版或修改版时，须附带完整许可证、保留版权声明并标注原作者 **BeefChan**。修改版须注明经过修改。详见 [LICENSE](LICENSE)。

随附字体、图标等第三方组件适用各自的许可证。字体和图标的许可证位于 [dpraw_recover/assets](dpraw_recover/assets/)。

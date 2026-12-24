<p align="center">
  <img src="screenshots/app_icon.png" width="136" height="136" alt="聆境 · Auralis 360"/>
</p>

<h1 align="center">聆境 · Auralis 360 (v1.5.3)</h1>

<p align="center">
  <b>用普通监听耳机，精准还原专业 7.1.4 / 9.1.6 杜比全景声混音棚的真实声场与结像</b><br/>
  跨平台多声道 BRIR / 虚拟声学棚双耳监听软件 · 支持 <b>Windows</b> & <b>macOS (Apple Silicon + Intel)</b><br/>
  提供 <b>独立桌面版 (Standalone)</b>、<b>VST3</b> 与 <b>AU</b>（macOS）三种形态
</p>

<p align="center">
  <a href="../../releases"><b>📥 下载最新版</b></a> ·
  <a href="#快速安装指南"><b>🚀 3 分钟上手</b></a> ·
  <a href="#分场景使用教程"><b>🎧 Apple Music / QQ 音乐 / DAW 教程</b></a> ·
  <a href="#常见问题-faq"><b>❓ 常见问题</b></a>
</p>

> ✨ **v1.5.3 重磅更新**：
> - **AVX2/NEON SIMD FFT + 4 级时间切片 MIMO 卷积引擎**：自研向量化 FFT（2048 点提速 ~15×）与 4 级非均匀分区跨周期时间切片，64 样本超低缓冲下彻底打散长脉冲算力尖峰（实测 16 路 1 秒 IR 块均 ~50 µs、重构精度 135.8 dB）；
> - **零外部依赖原生 AES69 `.sofa` 流式解析与多角度实测头追**：原生支持 `MultiSpeakerBRIR` 4D、`GeneralFIR` 3D 多姿态（含 22.2 × 144 朝向）与 `SimpleFreeFieldHRIR`，1.5 GB 文件毫秒级打开、支持随 6DoF 头追实时切换实测朝向；
> - **4 阶 HOA 空间脉冲（`.srir`）实时 3DoF 球谐域头追与 v2 无损格式**：支持 42 音箱真棚实时球谐旋转无极 3DoF 头追（误差 `< 4e-7`）及 float32/分通道 int16 无损封装；
> - **HpTF 离线预卷积真 0 延迟 PDC + 7 段 Monitor EQ 宿主自动化**：耳机线性相位 FIR 预烘焙进卷积核实现真 0 延迟，清理 APVTS 僵尸参数并完整暴露 7 段 Monitor EQ 自动化；
> - **完整继承全系列专业能力**：低延迟 6DoF 头追（5 种 OSC + OpenTrack UDP + 哈斯效应平移 + 头围 ITD）、实时闭环 ITU-R BS.1770-4 K-加权响度对齐 + Solo/Mute 响度冻结 + 9 套专业虚拟声学棚 + 11 款参考监听音箱 FIR 建模 + 249 款 AutoEq 耳机库。

---

## 为什么选择 聆境 · Auralis 360？

戴上普通耳机听多声道音乐或混音时，声音往往“缩在脑袋里”，难以判断声像前后、天空高度与混响比例。  
**Auralis 360** 通过自研零延迟频域 MIMO 卷积与参数化声学房间引擎，把 5.1 / 7.1.4 / 9.1.6 多声道信号实时渲染为带有真实房间反射与耳廓定位线索的双耳声场——无论你是 **全景声混音师**，还是想在电脑上用耳机听 **Apple Music / QQ 音乐杜比全景声** 的发烧友，都能获得接近实体监听棚的自然外化听感。

| 核心能力 | 规格与亮点 |
| :--- | :--- |
| **双引擎自由切换** | **真棚 BRIR 卷积引擎**（内置 SADIE II 约克大学真力 7.1.4 听音室，支持拖入自定义 `.wav` / `.aural` / `.sofa` / 4 阶 `.srir`） + **参数化虚拟声学棚**（9 套专业房间预设 + 11 款参考音箱 FIR 建模 + 氛围/尺寸/天空仰角实时可调） |
| **零延迟纯线性 DSP** | 自研 AVX2/NEON SIMD FFT + 4 级时间切片非均匀分区频域 MIMO 卷积（0 额外延迟、无周期尖峰）、HpTF 离线预卷积 0 延迟 PDC、真指数斜率 De-reverb、8-tap Kaiser-Sinc 分数校准延迟、ITU-R BS.1770 K 加权响度配平 Bypass、可选 `-0.5 dBTP` 4× 真峰值护耳限幅 |
| **53 套国际扬声器制式** | 覆盖 Dolby Atmos、ITU-R、MPEG-H、Auro-3D、NHK 22.2 等 53 套标准布局与 242 组跨制式缩混兼容矩阵，支持一键缩混检查与 3D 可视化房间单路 Mute / Solo |
| **个体化头耳模型 & 249 款耳机库** | 内置 SADIE II 同源 5 套精确镜像对称头耳模型（头围/耳屏距/耳廓高三参数自动匹配换头） + 249 款开源 AutoEq 耳机参量校准预设 + 7 段 Pro-Q 风格实时 RTA 监听 EQ |
| **现代化中文界面** | 10 套明暗主题（经典 / 樱花粉雪 / 冰雪 / 马卡龙 / 糖果弹窗 × 白天/黑夜），支持自动跟随系统深浅色、迷你视图、A/B 对比槽与一键热更新 |

> **能力边界说明**：本软件专注于跨平台桌面端与 VST3 / AU 宿主监听，**不支持 Pro Tools（无 AAX）**，不包含个人耳道声学实测硬件工具与商业内核级虚拟声卡驱动。

---

## 界面预览

| 主监听界面（3D 听音室 / 双引擎切换） | 监听 EQ / 实时 RTA 与 249 款耳机校准库 |
| :---: | :---: |
| ![主界面](screenshots/ui_main_cn.png) | ![EQ界面](screenshots/ui_eq_final.png) |

---

## 快速安装指南

请前往右侧 **[Releases](../../releases)** 下载对应系统版本：

### Windows（Windows 10 / 11 64 位）
1. 下载 **`Auralis_360_Win_Latest.zip`**（绿色便携包），解压到任意非系统盘目录（如 `D:\Auralis360\`，避免 `C:\Program Files` 权限限制）。
2. 双击 **`Auralis 360.exe`** 即可直接启动，无需安装运行库。
3. **如需在 DAW 中作为插件使用**：将 `Auralis 360.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3\`，重启宿主刷新插件即可。

### macOS（macOS 11.0+，Apple Silicon M 系列 & Intel 通用版）
1. 下载 **`Auralis_360_macOS_Latest.dmg`**，双击打开镜像，运行里面的 **`一键安装 Auralis 360.pkg`**。
2. 安装器会一次性自动完成：
   - 安装独立软件 `/Applications/Auralis 360.app`、**VST3** 与 **AU** 插件；
   - 自动安装并配置 **BlackHole 16ch** 16 通道虚拟声卡，并自动重启 CoreAudio 服务（**无需重启电脑**）；
   - 在桌面创建快捷方式并自动启动软件。
3. 如首次打开遇到 macOS“无法验证开发者”提示，可在「系统设置 → 隐私与安全性」底部点击**仍要打开**。

---

## 分场景使用教程

### 场景 1：macOS 听 Apple Music 杜比全景声（7.1.4 开箱直通，最推荐）
1. 打开 **Auralis 360**，软件会自动把 macOS 系统默认输出切换为 **BlackHole 16ch（7.1.4 12 声道）**，并将渲染后的双耳音频直通到你的耳机。
2. 打开 macOS 自带 **Apple Music**：进入 `音乐 → 设置 → 播放`，将 **杜比全景声** 设为 **`始终打开`**。
3. 播放任意带杜比全景声标识的歌曲，Auralis 360 界面 12 路电平表即会实时跳动。
   > **提示**：请关闭耳机本身（如 AirPods）的系统头部追踪/空间音频，避免二次双耳渲染导致声场发虚。

### 场景 2：Windows 听 Apple Music / QQ 音乐 / 系统全景声与打游戏（虚拟声卡桥接，零反作弊风险）
> 推荐通过标准虚拟声卡桥接，**零 DLL 注入、稳定性最高、绝不触发任何游戏反作弊**。

1. **安装虚拟声卡（二选一）**：
   - **日常立体声 / 轻量听歌**：安装免费 [VB-Cable](https://vb-audio.com/Cable/)；
   - **7.1.4 / 9.1.6 全景声与多声道游戏（推荐）**：安装 [VB-Audio Matrix](https://vb-audio.com/Matrix/)。
2. **配置 Auralis 360**：点击顶栏 `设置 → 音频与系统设置`：
   - **输入源**：选择刚装好的虚拟声卡（如 `VBMatrix In 1` 或 `CABLE Input`）；
   - **物理输出**：选择你的实体耳机或专业声卡（支持实体 ASIO 或 Windows Audio）。
   - **重要**：请在 Windows 声音属性中**关闭**物理耳机的“Windows Sonic / Dolby Access 耳机空间音效”，防止二次渲染。
3. **播放器设置**：
   - **Windows 系统 / 网易云 / B 站 / 游戏**：把 Windows 默认播放设备切到该虚拟声卡即可全局接管（打 5.1/7.1 游戏可在 Windows 声音设置里把虚拟声卡扬声器布局设为 5.1 或 7.1）。
   - **QQ 音乐（7.1.4 杜比全景声 / 臻品）**：输出设为虚拟声卡，关闭 QQ 音乐自带环绕/音效；加载标准 7.1.4 棚时路由选 `标准 7.1.4 / QQ音乐 (SMPTE)`。
   - **Windows 版 Apple Music（杜比全景声）**：
     - 普通无损立体声：直接走虚拟声卡即可通过 Auralis 360 渲染；
     - 杜比全景声（7.1.4 / 9.1.6）：Windows 版 Apple Music 需搭配 [Final Spatial Audio (NSp)](https://github.com/BestGreed/NativeSpatialPipe) 开启空间音频管线，在 Apple Music 中将杜比全景声设为 **始终打开**，NSp 输出指向 `VB-Audio Matrix`（7.1.4 / 9.1.6），即可在 Auralis 360 中完整渲染 12/16 路真多声道全景声。

### 场景 3：DAW 专业混音监听（Cubase / Nuendo / Reaper / Logic Pro / Studio One）
1. 在宿主中新建 **7.1.4** 或 **9.1.6** 监听总线 / Control Room 监听轨，插入 **Auralis 360（VST3 / AU）**，无需任何虚拟声卡。
2. **推荐监听调校步骤**：
   - 在顶部选择 **真棚 BRIR**（可拖入自测 `.wav` / `.aural` / `.srir`）或切换 **虚拟声学棚**（选房间预设与参考音箱型号）；
   - 打开「耳机校准」搜索你的耳机型号（249 款 AutoEq 预设），点按启用补偿；
   - 点击「头耳模型匹配」，输入头围 / 耳屏距 / 外耳廓高度，自动匹配最接近你听感的对称头耳模型；
   - 使用底部 **Bypass**（带 K 加权响度配平）、**Dim (-20 dB)**、**A/B 槽** 与 3D 房间单路 **M/S** 快速检查声像与各层平衡。

---

## 常见问题（FAQ）

- **Q：打开独立版后没有声音？**  
  A：请检查三件事：① 系统或播放器输出是否指向了虚拟声卡（Mac 为 `BlackHole 16ch`，Win 为 `VB-Cable` / `VBMatrix`）；② Auralis 360 音频设置里的「物理输出」是否指向了你正在戴的耳机；③ 主界面是否误触了 `Mute` 或把 `MASTER` 拉到了最低。
- **Q：听起来发闷或声像糊在一起？**  
  A：最常见原因是**开了双重空间音效**。请务必关闭操作系统自带空间音效、耳机驱动里的虚拟 7.1、以及播放器自带的环绕/均衡器，只保留 Auralis 360 单独渲染。
- **Q：如何加载自己的听音室脉冲（BRIR / SRIR）？**  
  A：直接把多声道 `.wav`（2N 声道交错）、`.aural` 或 4 阶 `.srir` 文件拖进 Auralis 360 主窗口松开即可实时切换。
- **Q：软件如何更新？**  
  A：点击顶栏 `设置 → 关于 → 检查更新`，内置多镜像国内免梯子自动拉取并校验 SHA-256，一键完成升级。
- **Q：遇到 Bug 或有功能建议怎么办？**  
  A：欢迎在本仓库的 **[Issues](../../issues)** 提交反馈。

---

## 许可与第三方声明

- **软件许可**：本仓库用于 **聆境 · Auralis 360** 的公开文档展示、版本发布与问题反馈，软件本体为闭源分发，详见 [LICENSE](LICENSE)。
- **开源组件与公开数据**：本软件基于 JUCE 8 构建，并参考了 AutoEq（MIT）耳机校准参数、SADIE II（University of York）公开头耳与房间脉冲数据，macOS 安装包内附开源虚拟音频驱动 BlackHole 16ch，完整声明详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 教程中提及的第三方工具（VB-Cable、VB-Audio Matrix、Final Spatial Audio / NSp、Apple Music 等）均由其各自官方独立提供，请从各自官方渠道下载。

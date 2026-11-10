[README.md](https://github.com/user-attachments/files/34620931/README.md)
# image-ppt

**作者：抖音 萌猪过河。**

图片转可编辑矢量 PPT，支持微软 PowerPoint 和 WPS PPT。无需配置独立识图 API，依靠所用智能体的多模态模型理解图片，再通过本地脚本创建图形和文字。

## 能做什么

- 将示意图、机理图、流程图等重建为可编辑的路径、形状、箭头和文本框。
- 在 Windows 中实时绘制：每创建一个原生对象，都会立即显示在所选软件里。
- 每次开始新的绘图任务时，让用户选择 **1. 微软 PowerPoint** 或 **2. WPS PPT**；已在当前请求中明确指定软件时直接使用指定项。
- 默认全程不自动保存，包括创建时、逐步绘制、完成时和异常时。完成的图保留在软件中，由用户手动保存。
- 保留可选的本地 PPTX 文件输出和 Illustrator 导出路线，详见 `SKILL.md` 与 `references/`。

## 怎么使用

把图片发给支持本地技能调用的多模态智能体，调用：

```text
$image-ppt 帮我把这张图片转换成可编辑矢量PPT，并实时显示绘制过程。
```

智能体会先让你选择：

1. 微软 PowerPoint
2. WPS PPT

选定后，软件会打开一个新的空白文稿，图形和文字随实际创建过程逐步出现。**绘制完成后请自行按 Ctrl+S 或使用“另存为”保存。默认不会自动生成一个已保存的 PPTX 下载文件。**

也可以直接指定：

```text
$image-ppt 使用WPS PPT重画这张图，保持文字和图形可编辑，不要自动保存。
```

识图、构图和几何编排由智能体完成，普通用户不需要先制作 SVG，也不需要额外购买识图服务或填写 API Key。

## 运行条件

- 智能体本身能够查看图片，并获得本地文件和程序执行权限。
- Windows 桌面环境，以及正常安装、可通过本地自动化接口调用的微软 PowerPoint 或 WPS 演示。
- 本地 Python 环境与 `requirements-runtime.txt` 中的依赖。本机已使用 Python 3.12 验证。

本机实测：微软 PowerPoint 16、WPS Office 12.1.0.28043。其他版本需按实际接口情况验证。macOS/Linux 保留文件输出路线，不代表已验证这两个软件的桌面实时绘图。

## 安装到其他电脑

以 Codex 为例，将技能源码文件夹放到该电脑的技能目录，通常是：

```text
C:\Users\<用户名>\.codex\skills\image-ppt
```

保留 `SKILL.md`、`README.md`、`agents/`、`references/`、`scripts/`、`requirements-runtime.txt` 和 `LICENSE`。

**`.venv/` 和 `runtime-profile.json` 属于本机运行环境，包含绝对路径，不能认为随文件夹复制到其他电脑后就能直接使用。** 迁移安装应使用源码建立新的本地环境，再生成运行配置；已有的本机环境可单独作为备份保留。

如果新电脑已经安装 Python，可在技能文件夹中打开 PowerShell，执行：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\requirements-runtime.txt
.\.venv\Scripts\python.exe .\scripts\configure_runtime.py --output .\runtime-profile.json --json
```

上面命令适用于新建的源码安装目录，不要覆盖其他用途的 Python 环境。安装 Python 依赖可能需要软件源网络连接；这与调用独立识图 API 是两件事。配置脚本只检测软件可用性，不会替用户选择软件或启动绘图。

其他智能体能否使用，取决于它是否能读取技能说明、理解图片并执行本地脚本，不保证所有平台直接兼容。

## 两种软件的区别

- **微软 PowerPoint：** 使用已验证的原生曲线路径与文本接口。
- **WPS PPT：** 对曲线使用高精度、可编辑的矢量节点进行重建；针对其接口差异保留真实孔洞，不使用白色遮盖或整图位图替代。技术说明见 `references/wps-compatibility.md`。

两种模式均为实际创建原生对象，不是将已完成的图用动画逐步显示。图片重建仍可能存在字体、微小轮廓或布局近似，使用前应对照原图检查。

SEM、照片和实测热图等数据图不应为了“全部可编辑”而虚构数据，应保留真实图像数据，并将标注等部分设为可编辑。

## 目录说明

| 文件或目录 | 用途 |
| --- | --- |
| `README.md` | 给用户看的安装与使用说明 |
| `SKILL.md` | 给智能体读取的工作流程与约束 |
| `agents/openai.yaml` | 技能名称、简介和默认提示 |
| `scripts/` | 本地绘图、几何处理和运行检测脚本 |
| `references/` | SVG 约定、软件兼容与进阶说明 |
| `requirements-runtime.txt` | Python 运行依赖 |
| `LICENSE` | 开源许可与版权声明 |

## 常见情况

- **没有开始绘图：** 先确认已选择软件、智能体有本地执行权限，并且所选软件的自动化接口可用。脚本返回 `needs_host_selection` 时表示还在等待选择，并未绘图。
- **没有生成 PPTX 文件：** 实时模式默认只绘图不保存，请到打开的文稿中手动保存。只有明确要求直接输出文件或授权保存时，才使用相应保存路线。
- **只运行脚本却没有识图：** 图片理解由智能体完成。脚本仅负责处理其给出的几何内容，不能单独充当识图模型。
- **迁移后提示路径不存在：** 在新电脑重建 Python 环境，并重新生成 `runtime-profile.json`，不要继续使用另一台电脑的绝对路径。

## 许可证

使用和分发时请保留随附 `LICENSE` 中的版权及许可声明。

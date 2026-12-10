# 项目技能安装记录

技能安装在 `.agents/skills/<name>/SKILL.md`，供从本仓库目录启动的 Codex 自动发现。
本次安装没有修改上游技能正文。完整来源和固定提交见 `skills-sources.json`；
保留了上游资源与许可证。Supervisor-Skills 根许可证补充到缺少许可证文件的技能目录。
各文件的许可声明应一并保留，其中部分技能注明 CC BY 4.0，仓库根声明 CC BY-NC-SA 4.0。

## 已安装

- hugohe3/ppt-master：`ppt-master`。
- HKUSTDial/Supervisor-Skills：`benchmark-paper-template`、`deep-research`、
  `drawio-reconstruction`、`figure-designer`、`idea-evaluator`、`intro-drafter`、
  `paper-polish`、`paper-writer`、`pre-submission-reviewer`、`rebuttal-guidance`、
  `tech-paper-template`、`vibe-research-workflow`。
- `formal-doc-revision` 来自 [Acyeee/gpt-writing-guide](https://github.com/Acyeee/gpt-writing-guide)，按 CC BY 4.0 保留出处和许可证。适用于正式中文文稿、开题报告和论文初稿的撰写与修改，无额外依赖。原记录中的 `Acyeee/gpt-writing` 地址返回 404。
- [Claude Scholar 的 Codex 分支](https://github.com/Galaxy-Dawn/claude-scholar/tree/codex) 提供 46 个项目技能，包括引文核验、文献整理、选题、论文写作和审稿回复。原许可随上游文件保留。
- [Academic Research Skills 的官方 Codex 版](https://github.com/Imbad0202/academic-research-skills-codex) 提供 `academic-research-suite`，包含文献研究、论文写作与同行评审、系统综述筛选等工作流。采用 CC BY-NC 4.0。

## 恢复依赖和使用

Claude Scholar 和 ARS-Codex 通过固定版本的 Git 子模块提供。首次克隆或更新后，在项目根目录运行以下命令即可获取这两套技能。项目技能入口使用符号链接，Windows 上可通过 WSL 检出和使用。

```bash
git submodule update --init
```

需要 Python 3.10–3.14。固定依赖按 Python 3.12 验证，依赖固定清单基于 Linux/Python 3.12。
在项目根目录运行：

```bash
bash scripts/setup-skills.sh
source .venv/bin/activate
```

脚本也会初始化两个子模块，然后创建独立虚拟环境，安装 PPT Master 和 Draw.io 所需依赖并运行完整性检查。启动 Codex 时将工作目录设为本仓库，可用 `$citation-verification`、`$academic-research-suite` 等技能名明确调用。需要用到 Zotero、Obsidian 或 ARS 的跨模型工具时，按上游说明配置对应集成。

## 验证与功能边界

- 全部 61 个 `SKILL.md` 的 YAML name/description 有效，名称与目录一致，无重复。
- Codex 0.172.0-alpha.2 的 app-server `skills/list` 对全部 61 个项目技能返回 `enabled=true`，项目技能错误列表为空。记录见 [技能发现结果](skills-discovery.json)。本次复测使用独立配置，仅验证技能发现。
- 新增的 `formal-doc-revision` 技能文件及许可证与固定上游版本逐字节一致。
- 首次安装时，PPT Master 的 `attribution_guard` 和原生图表导入、检查、导出测试通过，其中回归测试共 11 项。
- Python 依赖安装完成，pip check 通过；Draw.io crop_assist --help 正常运行。
- Draw.io Desktop/CLI 当前未安装：XML 编写和检查可用，但 `export_drawio.py`
  导出 PNG 需要安装官方 Draw.io 并设置 DRAWIO_PATH，Linux 无桌面时通常还需 Xvfb。
- Pandoc 已提供；LibreOffice 未安装，依赖它的 Office 渲染/预览尚未验证。
- OCR 可选依赖未专门配置；在线检索、AI 图片、语音服务需要对应网络或凭据，
  本次没有新增密钥、调用付费 API 或验证远程生成服务。
- 技能可识别不代表每个生成工作流都已端到端验证。未运行完整 PPT 生成、
  Draw.io 图像导出或新增套件的端到端工作流。

<p align="center">
  <img src="docs/assets/tavernweave-v1-cover.png" alt="TavernWeave 封面：一台把角色卡、世界书、设计资料与工程模块织在一起的工作台" width="100%">
</p>

<h1 align="center">TavernWeave X 无限月读 · DSH 分叉</h1>

<p align="center"><strong>23 个角色卡工程 Skill，装进 DeepSeek Harness；这个分叉额外给了三个注入开关。</strong></p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-2f6f4f"></a>
  <img alt="DeepSeek Harness" src="https://img.shields.io/badge/DeepSeek%20Harness-0.2.2--rc.5-4b6bfb">
  <img alt="upstream" src="https://img.shields.io/badge/upstream-2.4.0-8a2be2">
  <img alt="skills" src="https://img.shields.io/badge/skills-23-1f6feb">
  <a href="https://github.com/LiarMTTT/TavernWeave"><img alt="upstream repo" src="https://img.shields.io/badge/source-LiarMTTT%2FTavernWeave-555"></a>
</p>

<p align="center">
  <a href="#这是什么">这是什么</a> ·
  <a href="#本分叉多了什么">本分叉多了什么</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#三个开关">三个开关</a> ·
  <a href="#23-个-skill">23 个 Skill</a> ·
  <a href="#目录">目录</a> ·
  <a href="#与上游同步">与上游同步</a> ·
  <a href="#许可">许可</a>
</p>

---

## 这是什么

TavernWeave（TW）是一套给角色卡工程用的 Skill 集合：写卡、拆世界书、设计内嵌界面、跑正则与变量、审查安全与性能、验收打包，一共 23 个，按任务加载。

这个仓库是它在 **DeepSeek Harness（DSH）** 上的插件形态，从 [LiarMTTT/TavernWeave](https://github.com/LiarMTTT/TavernWeave) `2.4.0` 分叉而来。插件包含三样东西：

- **23 个 Skill** —— `skills/`，与上游逐字节一致，没有本地改写；
- **Host Front Door** —— 一段常驻系统提示，管大白话、任务路由、Soul 触发词与证据门；
- **神之手面板** —— 轮盘、完整浮窗、世界书读写、前端设计＆动效资料库、项目与卡管理。

## 本分叉多了什么

上游把这些注入写死在代码里，想少注入一点只能改文件。这个分叉把它做成设置项，就在 DSH 的 **设置 → TavernWeave**：

![设置 → TavernWeave：三个注入开关](docs/assets/dsh-injection-switches.png)

| 开关 | 关掉之后 |
| --- | --- |
| **启用 TavernWeave** | 不注入技能、不注入前门，面板不渲染，`/godhand/*` 全部回 503；设置页本身保留，方便重新打开。下面两项会一起显示为关闭 |
| **注入 23 个 Skill** | 新会话的技能目录里看不到 TW 的技能，正文也不会被加载 |
| **注入 Host Front Door** | 系统提示里不再有那 40 多行前门规则 |

三个字段都是 DSH 的 **volatile 配置**：拨一下写进 profile 的 `cordis.patch.yml`，Loader 原地更新引用并广播 `loader/volatile-update`，**不重挂插件、不用重启**。前门是静态提示段落，改不了引用，所以收到事件后注销旧的再挂新的。

## 快速开始

### 前置

- DeepSeek Harness 桌面版（实测 `0.2.2-rc.5`）
- Node.js ≥ 22，只用于打包

### 构建插件包

```bash
git clone https://github.com/xkzm123/TavernWeave.git
cd TavernWeave
node scripts/build-dsh-plugin.mjs
# 产物：dist/dsh/TavernWeave-DSH-v2.4.0.tgz
```

> Windows + Node 24 上这个脚本可能在 `cpSync` 阶段崩掉（`0xC0000409`）。等价的手工暂存步骤写在 [FORK-NOTES.md](FORK-NOTES.md)。

### 安装

DSH 桌面版：**插件 → 添加插件 → 安装第三方插件 → 本地路径 / tarball**，选上面那个 `.tgz`，装完启用 bundle。

CLI 或 Web profile：

```bash
dsh plugin --profile <profile> add <tarball 路径>
```

`desktop` profile 由桌面壳管理，不要直接用 CLI 改。

### 验证

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\verify-install.ps1 `
  -TargetRoot "$env:USERPROFILE\.dsh\profiles\desktop\node_modules\liarmttt-tavernweave-dsh" `
  -Layout plugin
```

期望回执：

```text
INSTALLATION VERIFIED: 23/23
Library: present-and-matched
Soul: present-and-matched
```

装完刷新页面（`Ctrl+R`），设置左侧导航会多出 **TavernWeave** 一行。

## 三个开关

| 项目 | 生效时机 |
| --- | --- |
| 技能目录 | 按会话组装。关掉后新会话一定干净；已开着的会话要到下一次组装才更新 |
| 前门 | 下一次组装系统提示时生效 |
| 面板与 `/godhand/*` | 总开关一变就生效，面板立刻隐藏、接口立刻回 503 |

总开关关闭时，下面两项会**一起显示为关闭并置灰**——它们此时不生效。你原来的取舍仍保留在配置里，重新打开总开关就按原样恢复，不会被冲成默认值。

<p align="center">
  <img src="docs/assets/dsh-injection-master-off.png" alt="总开关关闭后，下面两个子开关一起显示为关闭并给出提示" width="620">
</p>

开关状态存在 profile 的 `cordis.patch.yml`：

```yaml
- id: tavernweave-dsh
  name: liarmttt-tavernweave-dsh
  config:
    injectSkills: false
```

想彻底回到默认，把这段 `config` 删掉即可（默认全开）。

## 23 个 Skill

| 分组 | Skill |
| --- | --- |
| 入口与协作 | `activate-tavernweave-soul` · `consult-tavernweave-library` · `orchestrate-project-blueprint` · `reflect-on-vibe-code-growth` · `rewrite-natural-prose` · `code-quality-workflow` |
| 制卡与世界书 | `tavern-card-builder` · `worldbook-design-and-writing` · `sillytavern-card-components` · `sillytavern-card-pipeline` · `sillytavern-component-update` · `sillytavern-database-rolecards` · `sillytavern-rolecard-performance` · `sillytavern-rolecard-security` |
| 运行时与前端 | `sillytavern-embedded-ui` · `sillytavern-render-regex-pipeline` · `sillytavern-runtime-debug` · `sillytavern-api-reference` · `sillytavern-extension-dev` · `sillytavern-media-live2d-runtime` · `shadcn-tailwind-ui` |
| 资料与运营 | `build-work-library` · `rolecard-workshop-ops` |

每个 Skill 都是「目录 + `SKILL.md` + 按需读取的 `references/`」，模型先看目录摘要，真正要用时才加载正文。

## 目录

```text
skills/                     23 个 Skill，与上游一致，不改
host-adapters/dsh/plugin/   插件源码
  index.js                    宿主：技能提供方、前门段落、Config 开关
  client.js                   浏览器：神之手面板 + 设置页
  godhand-host.js             /godhand/* 文件与项目接口
host-adapters/              Codex / Claude / Antigravity 的适配与说明
scripts/                    构建、安装、核验脚本
docs/                       资料与截图
FORK-NOTES.md               本分叉改了什么、怎么构建、怎么验证
README.upstream.md          上游 README 原文，查宿主适配细节用
```

## 与上游同步

```bash
git remote add upstream https://github.com/LiarMTTT/TavernWeave.git   # 只需一次
git fetch upstream
git rebase upstream/main
```

`skills/` 可以直接跟随上游；`host-adapters/dsh/plugin/` 下这三个文件有本地改动，冲突时保留开关逻辑，再把上游的新内容补进来。

## 已知边界

- **只在 DSH Desktop `0.2.2-rc.5` 上实测**。上游也声明 DSH 仍是 Developer Preview，换版本要重跑核验。
- 技能目录按会话组装，已开着的会话不会立刻少掉技能。
- 总开关不卸载插件，只是让所有注册面停止工作；要彻底移除仍在插件页停用或卸载 bundle。
- 面板隐藏依赖客户端能拿到 `configForms`。宿主没有这个服务时，设置页不会出现，其余功能照常。

## 许可

[PolyForm Noncommercial 1.0.0](LICENSE)，非商业使用。

上游作者 [LiarMTTT](https://github.com/LiarMTTT/TavernWeave)；本分叉由 [xkzm123](https://github.com/xkzm123) 维护，与上游作者无隶属关系。

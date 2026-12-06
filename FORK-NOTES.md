# TavernWeave DSH fork · 注入开关

来源：`https://github.com/LiarMTTT/TavernWeave` @ `f9863d2`（2.4.0）
分支：`feat/injection-switch`
技能：`skills/` 23 个目录、471 个文件，**未改动**（逐文件 SHA-256 与上游一致）。

## 改了什么

| 文件 | 改动 |
| --- | --- |
| `host-adapters/dsh/plugin/index.js` | 新增 `Config`（三个 `.volatile()` 布尔）；技能 provider 常驻 + 开关一翻就 `invalidate()` 宿主目录缓存；前门段落常驻注册，`text` 是**函数**，每次组装提示时读开关 |
| `host-adapters/dsh/plugin/client.js` | 新增 `settings.section`（id `tavernweave`，导航名 `TavernWeave`）与三个开关组件；面板四个席位用 `gated()` 包一层，总开关关闭时整体不渲染 |
| `host-adapters/dsh/plugin/godhand-host.js` | `register()` 统一加 503 闸门：总开关关闭时所有 `/godhand/*` 直接拒绝 |
| `package.template.json` / `package.json` | 新增依赖 `@deepseek-ai/schemastery`（`Config` 需要） |

## 开关语义

- `enabled`：总开关。关闭后不注册技能、不挂前门、`/godhand/*` 一律 503、面板不渲染；设置页本身保留。界面上下面两项同时显示为关闭并置灰，但**保留原选择**，重新打开总开关后按原样恢复。
- `injectSkills`：只控制 23 个 Skill 是否进入技能目录（正文按需加载，不加载就不占上下文）。
- `injectFrontDoor`：只控制前门段落是否注入系统提示。

三个字段都是 volatile：设置页写入 → 写进 profile 的 `cordis.patch.yml` → Loader 原地更新引用，**不重挂插件**。

**热切换怎么实现的（2.4.0-fork2 起）**：前门只注册一次，`text` 传的是函数而不是字符串。DSH 的 `SystemPrompt.assemble()` 每一步都会执行 `section.text(context)`，`renderPrompt()` 再把渲染成空串的段落丢掉；开关就在那个函数里读。所以开关一变，**下一次组装提示就按新值走**，不依赖 `loader/volatile-update` 是否发出、也不依赖手里还留着旧的 disposer。

> 旧实现（2.4.0）把前门文本在挂载时快照成字符串，只靠 `loader/volatile-update` 事件 dispose 再重挂。该事件在本机 DSH 上对这个条目没有到达插件（`~/.dsh/tavernweave-dsh.log` 早期只有 `apply` / `front-door`，没有一条 `volatile-update`），于是设置页的开关、profile 文件、客户端浮窗都变了，已挂上的提示段落却没人摘——只有重启才恢复。验证方法见文末「验证」第 2 条。

**技能目录另有缓存（2.4.0-fork3 修）**：`@deepseek-ai/dsh-skill` 把合并后的目录按 `(cwd, scope 链, revision)` 缓存，`revision` 只在 provider 注册/注销时自增。旧实现每次读都换一个 provider 对象返回（`skillsOn() ? createProvider(...) : EMPTY_PROVIDER`），但缓存键没变，于是：

- 启动时开关是关的 → 第一次读把**空目录**写进缓存 → 之后打开开关，技能永远出不来（Soul 浮窗一直「Soul 不可用」）；
- 启动时开关是开的 → 第一次读缓存了 23 个技能 → 之后关掉，技能仍然在提示词里。

现在 provider 常驻、`list()`/`get()` 现读开关，并在 `loader/volatile-update` 里调注册时拿到的 `control.invalidate()` 主动清缓存；`list()` 里也带一次状态对比兜底（缓存未命中时自愈）。客户端另外在「开关变化」和「打开 Soul 浮窗」时重拉 `remote.skills.list`，否则界面上的目录要等换会话才更新。

## 构建

仓库自带的 `scripts/build-dsh-plugin.mjs` 在本机 Node 24 上会在 `cpSync` 递归复制时崩溃（0xC0000409）。用等价的手工暂存代替：

```bash
FORK=<repo>/tavernweave-fork
STAGE=/c/Users/xkzm/tw-dsh-stage-fork/package
rm -rf /c/Users/xkzm/tw-dsh-stage-fork
mkdir -p "$STAGE/assets" "$STAGE/locale" "$STAGE/skills"
cd "$FORK/host-adapters/dsh/plugin"
cp index.js client.js godhand-host.js cordis.patch.yml icon.png README.md "$STAGE/"
cp locale/en.json locale/zh.json "$STAGE/locale/"
cp "$FORK/LICENSE" "$STAGE/LICENSE"
cp -r "$FORK/skills/." "$STAGE/skills/"
sed -n '2,44p' "$FORK/host-adapters/tavernweave-front-door.md" > "$STAGE/assets/front-door.md"
node -e "const fs=require('fs');const t=fs.readFileSync(process.argv[1]+'/package.template.json','utf8');fs.writeFileSync(process.argv[2]+'/package.json',t.replaceAll('\${TW_VERSION}','2.4.0'))" "$FORK/host-adapters/dsh/plugin" "$STAGE"
cd "$STAGE" && npm pack --pack-destination 'C:\Users\xkzm\tw-dsh-stage-fork\out'
```

产物：`TavernWeave-DSH-v2.4.0-forkN.tgz`（每次改完换一个 N，pnpm 才会重新装）。

## 安装

用 `plugin_manager`（desktop profile 由桌面壳管理，不要直接跑 `dsh plugin --profile desktop`）：

```
install_bundle  target = <tgz 绝对路径>
```

## 验证

1. 设置 → TavernWeave：三个开关应显示为开，写入后 `profiles/desktop/cordis.patch.yml` 出现 `id: tavernweave-dsh` 的 `config` 块。
2. 宿主逻辑（技能列表/前门渲染/总开关）可脱离 UI 验证：用真 `Loader` + 真 `SystemPrompt` 起一个假宿主，`assemble()` + `renderPrompt()` 看前门在不在；关键是**不发 `loader/volatile-update`、只翻引用**也必须立刻生效。
3. 面板隐藏需要看界面：关总开关后轮盘、会话头按钮、输入栏浮窗都不出现。

## 已知边界

- 技能目录按会话组装：关掉 `injectSkills` 后**新会话**一定看不到，已开着的会话下一次组装才会更新。
- 前门在**下一步**生效：`assemble()` 每个 model step 跑一次，所以当前正在跑的那一步不会变，下一次组装（下一个用户消息或下一次工具迭代）就按新值。
- 诊断日志 `~/.dsh/tavernweave-dsh.log` 每次启动写两行（`apply`、`front-door`），翻开关时写 `volatile-update`。不需要时删掉 `index.js` 里的 `DEBUG_LOG`/`log()`/`describeFlag` 三个定义即可。
- 总开关不卸载插件本身（Loader 仍持有这个 fiber），只是让所有注册面停止工作；要彻底移除仍然是在插件页停用/卸载 bundle。
- 前门重新挂载依赖 `loader/volatile-update`；若某个宿主版本不发这个事件，前门要等下次重挂插件才变。

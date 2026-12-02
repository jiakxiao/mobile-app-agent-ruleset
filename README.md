# 移动应用开发与发布 · AI 规则集（Android / HarmonyOS 原生）

一套给 AI 用的“上岗证书”。它不教 AI 怎么写代码，它管 AI 不许猨弄：不许跳阶段、不许虚报、不许功能缩水、不许把“我不会”写成“环境不行”。

---

## 一、为什么采用 AGENTS.md 形式

本仓库的主体是 `AGENTS.md`，依据 [agents.md](https://agents.md/) 开放标准（纯 Markdown、就近生效、用户指令优先）。好处：

- 一套文件同时能被豆包、Cursor、Claude Code、GitHub Copilot、Codex 等读取，不用每个工具维护一份；
- 无需数据库与插件，改 Markdown 就生效；
- 分层：根目录总控 + `rules/` 分册，避免把几万字塞进一个 prompt。

---

## 二、目录结构

```
mobile-app-agent-ruleset/
├── AGENTS.md                  # 总控：十条铁律、门禁表、证据等级、禁止话术
├── README.md                  # 本文件：启用方式与维护规则
└── rules/
    ├── 00-core.md             # 执行契约、阻断举证协议、九态、DoD、反敷衍 30 条、审计模式
    ├── 10-android.md          # Android A0～A12 全流程门禁 + 高频驳回原因 + 平台坑
    ├── 20-harmony.md          # 鸿蒙 H0～H12 全流程门禁 + ArkTS 硬约束 + 签名四件套
    ├── 30-cross-platform.md   # 双端 14 维差异对照 + 一致性规则
    └── 40-prompts.md          # 启用卡、阶段提示词、审计提示词、交接提示词
```

---

## 三、三种启用方式

### 方式 1｜在新聊天里发链接（推荐，零配置）

新会话第一句直接贴（标准卡）：

```
开始前先读这两份规则，读完回我一句“已读并接受门禁制”，再开工：
https://raw.githubusercontent.com/jiakxiao/mobile-app-agent-ruleset/main/AGENTS.md
https://raw.githubusercontent.com/jiakxiao/mobile-app-agent-ruleset/main/rules/00-core.md

平台：Android 原生（读 rules/10-android.md）
当前门禁：A2
包里：com.<你确认的包名>
环境：Android Studio <版本>，真机 <型号>/<系统版本>
任务：<一句话>
```

鸿蒙把第二行换成 `rules/20-harmony.md`，双端再读 `rules/30-cross-platform.md`。

### 方式 2｜本地文件

把仓库下载为 zip，把 `AGENTS.md`（必须）与对应分册作为附件发给豆包，开头写：`以附件《AGENTS.md》为强制规则，冲突时以我的指令为准`。

### 方式 3｜IDE 内（Cursor / Claude Code / Copilot / Codex）

```bash
git clone https://github.com/jiakxiao/mobile-app-agent-ruleset.git
git submodule add ...   # 或直接把内容拷到你项目根目录
```

- Cursor：根目录 `AGENTS.md` 自动生效，也可拷到 `.cursor/rules/`
- Claude Code：`ln -s AGENTS.md CLAUDE.md`
- Copilot：拷到 `.github/copilot-instructions.md`

---

## 四、GitHub 与聊天框怎么打通的

| 环节 | 做法 |
|---|---|
| 授权 | 豆包侧的 GitHub 连接器已授权到 `jiakxiao`，可读写本仓库（建仓、提交均已完成） |
| 读取 | 公开仓库可直接用 `raw.githubusercontent.com` 链接读取；无需逐次授权 |
| 写入 | 你在豆包里说“把某条规则补进仓库”，可直接提交；涉及删除/改公开性会先问你 |
| 更新生效 | 每次 commit 后，新会话拉到的就是最新版；旧会话可能缓存，必要时在链接后加 `?v=20261202` 破缓存 |
| 想改私有 | Settings → 最下方 Danger Zone → Change visibility → Private；之后读取需登录授权 |

**注意**：公开仓库意味着此规则集对外可见（内容不适合放密钥/内容内部信息，请不要把真实包名以外的敏感信息写进去）。

---

## 五、上手五步

1. 新会话贴启用卡 → 确认 AI 回“已读并接受门禁制”
2. A0/H0：让它先出《资质判定表 + 渠道清单 + 首发范围》，冻结后才往下
3. A2/H2：包名、签名方案、SDK 版本基线定死（这三个后面改代价极大）
4. A3/H4：先跑通空壳真机安装，再开功能（千万别让它一口气写 20 个页面）
5. 每轮结尾固定发《三栏报告》提示词；每两三天发一次《审计：证据》查岗

---

## 六、规则维护

- 所有条目用 **强制语气**（必须/禁止/不得），不得写“建议可以”
- 新增坑点：加到对应分册附录，并在下方变更记录记一行
- 版本号在每个文件末尾；大改版才升主版本
- 规则冲突时：用户当前指令 > AGENTS.md > rules/*.md > 模型默认习惯

### 变更记录

| 日期 | 版本 | 内容 |
|---|---|---|
| 2026-12-02 | v1.0 | 初版：总控 + 核心协议 + 安卓 13 关 + 鸿蒙 13 关 + 双端对照 + 提示词库 |

---

## 七、适合谁用 / 不适合谁用

**适合**：独立开发者、小团队用 AI 写 App；需要上架审核、担心 AI 中途走样的人。

**不适合**：只想让 AI 生成一个 Demo 截图的人——这套规则会显著增加轮次与证据成本（但能避免上线后回炉）。

---

License: MIT

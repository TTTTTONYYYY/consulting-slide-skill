# Consulting Slide Skill

一套面向咨询场景的 **多入口、高可编辑性 PPT 协作 Agent Skill**（兼容 Claude Code / Codex / Antigravity）。

## 设计理念（软硬约束分离）

1. **多入口灵活路由，不机械走死流程**：
   - **Mode A**：从零研究 → 定 Storyline → 写文案与版式建议 → 出示意图预览 → 生成可编辑 `.pptx`；
   - **Mode B**：已有定稿文案 → 直接出示意图或 `.pptx`；
   - **Mode C1（以图 1:1 还原）**：Mentor 直接给图 → 跳过前序步骤，视觉解析后直接还原为 100% 可编辑的原生 `.pptx`；
   - **Mode C2（同章节风格锚定）**：给一张同章节参考图 + 新内容 → 提取该章节的视觉骨架与风格，生成同章节高度统一的新页面；
   - **Mode D**：丢入已有 `.pptx` → 做口径/Action Title/排版质检与精修。
2. **版式自由（Soft Principles） + 交付铁律（Hard Constraints）**：
   - 不把 Layout 写死成几个呆板模板，保留 Agent 根据业务逻辑自由创新版式的能力（详见 `references/design_principles.md`）；
   - 只锁死真正决定交付质量与修改效率的红线：形状内嵌多段落文本（禁零散文本框）、统一微软雅黑、原生可编辑 Chart & Table、安全边距与渲染图视觉自检闭环。
3. **VI 主题与流程解耦**：
   - 配色、字号、安全区全部外置在 `references/vi_tokens.json`，切换公司或客户主题只需改配置文件，不污染主逻辑。

## 目录结构（纯文本轻量化 Skill）

```text
consulting-slide-skill/
├── SKILL.md                        # 主技能指令（多入口路由 + 4 阶段门禁 + 6 条可编辑铁律 + 视觉自检）
└── references/
    ├── vi_tokens.json              # 默认 VI 配色/字体/安全边距基准（可按需灵活调整）
    ├── copywriting_rules.md        # 语言与文案风格参考
    └── design_principles.md        # 软性视觉与排版风格参考（不锁死模板）
```

## 如何在 Claude Code / Agent 中使用

1. 安装依赖：`pip install python-pptx`（如需自动渲染自检：`brew install --cask libreoffice poppler`）。
2. 在 Claude Code 中直接引用该目录，或将其软链到 `~/.claude/skills/consulting-slide-skill`：
   - 全流程：`用 consulting-slide-skill 帮我做一页阿里 vs 腾讯出行场景对比的 Slide，先和我对齐内容`
   - 以图生 PPT：`用 consulting-slide-skill，严格按这张参考图生成一页可编辑的 PPTX，字体用微软雅黑`

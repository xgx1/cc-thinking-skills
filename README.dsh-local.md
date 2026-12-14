# cc-thinking-skills

DSH 技能分组仓：**cc-thinking-skills**

- **上游**：https://github.com/tjboudreaux/cc-thinking-skills （MIT）
- **说明**：本仓保留与上游 1:1 一致的目录结构与 28 个技能文件；上游只作祖先与对照——**不要用上游覆盖本地**。

## 本仓的本地改动（相对上游）

上游给全部 28 个技能都加了 `disable-model-invocation: true`。
为配合本机「选项光谱（`option-spectrum`）」方案同时避免 28 个技能一起污染模型目录，本仓仅对以下 **4 个精选技能**移除了 `disable-model-invocation: true`，使其对模型自动可见可调：

- `thinking-first-principles`（第一性原理拆假设）
- `thinking-pre-mortem`（高风险上线前事前验尸）
- `thinking-reversibility`（单向门 / 双向门可逆性评估）
- `thinking-second-order`（二阶与延迟连锁后果推演）

其余 24 个技能保持上游原样（`disable-model-invocation: true`）：不会进入模型 `<available_skills>` 目录，用户需要时仍可用斜杠命令显式调用。

由 `dsh-extensions/install-skill.sh` 软链进 `~/.dsh/skills/`。

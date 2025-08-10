# ZenRead - Read-It-Later 独立应用 PRD

## 产品定位
- **ZenRead** 是面向「阅读稍后」场景的独立应用，专注极简的阅读与标注体验。
- 与 `yourPXO` 并列管理；`yourPXO` 已内置 ZenRead 能力，ZenRead 提供「分体使用」选项给偏好专业阅读体验的用户。
- 集成 `byenatOS`，将阅读内容映射为 HiNATA，并持续驱动用户的 PSP（Personal System Prompt）迭代。
- 当用户使用同一账号登录多个具备 `byenatOS` 能力的 App（如 `yourPXO`、`ZenRead`、`ZenNote`），默认共享「唯一」的 HiNATA 库与 PSP（账号级）。支持在账号级 PSP 之上叠加 App 级 Overlay（可选）。

## 目标用户
- 重度信息摄入与阅读管理用户
- 希望与 Pocket/Instapaper 等服务联动的一站式用户
- 倾向分体使用、保持 App 职责单一的用户

## 核心能力
1) 阅读稍后收集
- URL 一键保存、系统分享菜单接入、剪贴板监听
- 与 Pocket/Instapaper 双向同步（含去重与冲突合并）

2) 阅读与标注
- 离线阅读、字体与主题、阅读进度自动保存
- 高亮标记、划线、批注；导出 Markdown/PDF

3) HiNATA 映射（byenatOS）
- 规则：ArticleTitle/Selection → `Highlight`；FullText/Notes → `Note`
- 元数据：`Source=zenread`、`Tag=[reading, source]`、`Access=Private`（默认）
- 质量校验与摘要、标签建议、向量嵌入由本地算子提供

4) 检索与组织
- 全文检索、标签/时间/来源筛选、智能聚类
- 阅读统计与偏好画像（供 PSP 参考）

## 系统集成与共享策略
- 账号级共享（默认）：同一账号下，`yourPXO`、`ZenRead`、`ZenNote` 共享唯一 HiNATA 与 PSP。
- App 级 Overlay（可选）：在账号 PSP 之上叠加 `ZenRead` 的输出风格、摘要长度、阅读偏好等约束。
- PSP Scope：`Scope=account`（默认）或 `Scope=app`（合成账号 PSP + ZenRead Overlay）。

## 关键交互流（概要）
1) 保存文章 → 生成基础 HiNATA → 本地算子增强 → 校验通过 → 入库（账号级）
2) 打开文章阅读 → 产生高亮/批注 → 增量更新 HiNATA → 触发 PSP 迭代
3) 与 Pocket/Instapaper 同步 → 去重与冲突解决 → 合并更新 HiNATA

## 非功能性要求
- 隐私：本地优先，端到端加密；不向 `byenatOS` 传递用户标识
- 性能：打开列表 < 300ms；离线可用；批量入库与后台增强

## 与 yourPXO 的关系
- `yourPXO` 包含 ZenRead 的 RIL 能力；ZenRead 作为专业阅读独立 App，共享同一账号下的 HiNATA/PSP，二者为多输入源的并行形态。

## 并行关系与选择建议
- **All-In-One 工作流**：优先选择 `yourPXO`，在一个应用内完成收集-阅读-写作闭环。
- **专注阅读/稍后读**：选择 `ZenRead`，获得极简阅读与标注体验。
- **自由切换**：同一账号下，三者默认共享「唯一」HiNATA 与 PSP（账号级），应用间可无缝切换，无需迁移数据。
- **App 级 Overlay**：可选开启 `ZenRead` 的阅读偏好 Overlay，在不破坏账号级 PSP 的前提下塑造输出风格。

## 跨应用无缝切换（HiNATA/PSP 共享）
- **登录与共享**：使用同一账号从 `ZenRead` 切换至 `yourPXO`，历史高亮/批注所形成的 HiNATA 与 PSP 可直接使用。
- **Scope 策略**：默认 `Scope=Account`；如配置 `Scope=App`，则在账号 PSP 上叠加 `ZenRead` Overlay。
- **一致性保障**：跨应用采集与标注均按映射规则入库，保障检索、聚类与 AI 对话上下文一致。

## AI Chatbot 个性化（基于 PSP）
- 阅读偏好、摘要长度与标注风格沉淀于共享 PSP；在 `yourPXO` 或其他 `byenatOS` 能力 App 的对话中默认生效。
- 开启 App 级 Overlay 时，以「账号级 PSP + ZenRead Overlay」参与推理与生成。



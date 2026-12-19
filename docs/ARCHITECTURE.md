# 架构（规划）

## 选型
| 层 | 选择 | 理由 |
|---|---|---|
| 前端 | Next.js App Router + TypeScript + Tailwind CSS | 页面与服务端逻辑一体，AI 辅助开发友好 |
| 数据与认证 | Supabase（PostgreSQL / Auth / Storage） | 一站式，行级安全 RLS 做数据隔离 |
| 向量检索 | pgvector | 个人知识语义检索 |
| AI | 模型 API（服务端调用）+ Embedding | 密钥不进前端；保持模型可替换 |
| 部署 | Vercel + Supabase Cloud | 低成本起步 |

第一版不引入微服务与复杂 Agent 编排；有明确需求再加。

## 数据表（初版）
profiles（身份）· spaces（空间）· conversations / messages（对话）· memories（长期记忆）· documents / document_chunks（文档与切片）· ai_usage（用量与成本）

每张用户数据表以 user_id 关联并启用 RLS，权限在数据库层强制，不靠前端隐藏。

## AI 问答流程
验证登录 → 检查权限与配额 → 读取相关记忆 → 检索个人知识 → 组装上下文 → 调用模型 → 返回回答与来源 → 保存记录 → 询问是否存为长期记忆（用户确认才存）。

## 成本纪律
免费额度起步，AI 调用设配额防失控；首月预算上限先定死，超支先停后议。

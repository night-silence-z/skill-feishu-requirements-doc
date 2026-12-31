---
name: feishu-requirements-doc
description: "仅当用户或项目规则明确调用旧名 $feishu-requirements-doc 时使用。转交 $feishu-prd-writer。"
metadata:
  internal: true
  renamed-to: "feishu-prd-writer"
---

# 飞书 PRD 需求文档助手（旧名兼容）

按原请求使用 $feishu-prd-writer，保留用户已经确认的范围、限制和已有工作。不要重复启动两个流程。

1. 优先读取本机已安装的 $feishu-prd-writer 的 SKILL.md。若技能清单尚未刷新，读取本目录同级的 `../feishu-prd-writer/SKILL.md`，确认名称为 `feishu-prd-writer`。
2. 从新入口所在目录解析参考文档、脚本和资源，依照新入口执行原任务。无需用户重发任务。
3. 如果找不到新入口，说明需要安装 `feishu-prd-writer`，可使用 `npx skills add night-silence-z/skill-feishu-requirements-doc --skill feishu-prd-writer`。未经授权不安装，也不覆盖已有修改。

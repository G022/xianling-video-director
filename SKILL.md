---
name: xianling-video-director
description: "《显灵》系列AI视频导演技能：将剧本转成分镜与可生成提示词，融合成人动作模板、角色连续性与系列结构。使用于新集启动、分镜制作或提示词生成。"
type: workflow
lifecycle: active
---

# 《显灵》系列视频导演

将《显灵》风格短剧剧本转换为分镜、角色连续性资产与可直接使用的模型提示词。优先读取系列启动模板与成人动作模板。

## 核心工作流

1. 读取 `references/xianling-series-template.md` 获取启动结构与输出规范。
2. 锁定角色、空间、服装与光线状态。
3. 成人段调用 `references/adult-action-templates.md`，必要时结合 RuiC-PoseAtlas。
4. 运镜参考 `references/camera-46.md`。
5. 输出分镜表 + 每段可复制提示词（含动作、机位、声音、连续性约束）。

## 关键参考

- 系列启动模板与结构：`references/xianling-series-template.md`
- 成人动作模板库：`references/adult-action-templates.md`
- 46条运镜：`references/camera-46.md`

## 执行原则

- 已知系列信息不重复询问。
- 每镜只补变化，保持角色与空间连续。
- 提示词只写工具可执行内容：主体、动作、环境、机位、光线、声音、时长。
- 成人段动作逻辑严格遵循模板，结束状态明确。
- 用户只要提示词时直接输出可复制内容。

## 输出格式

- 分镜表（时间 / 画面 / 声音 / 连续性备注）
- 独立提示词块（每段30秒左右）
- 全局负面提示与角色锁定描述

---
name: personal-manual-interview
description: Use when the user wants AI to understand them better, create a personal manual, run a life-coach-style self interview, build personal context for agents, generate an AI-readable self knowledge base, or mentions AI 更懂你、个人说明书、life coach 访谈、Ikigai、人生 8 大平衡面、AI 协作边界. Produces a structured personal manual through one-question-at-a-time open interviews.
---

# Personal Manual Interview

## Purpose

Run a staged interview that helps a user turn lived experience into an AI-readable personal manual. The goal is not personality typing, business coaching, or a vague coaching conversation. The goal is to help future AI agents understand who the user is, how they judge, what their distinctive taste is, what life balance they want, and what collaboration preferences AI should respect.

When the user already has existing personal notes, a knowledge base, prior interview material, or asks to run this inside an existing workspace, do not begin by asking them to introduce themselves. First read the available personal material, draft a concise identity summary, then ask the user to correct or add to it. Use direct self-introduction questions only when there is no prior material.

Use this skill when the user asks for:

- 让 AI 更懂我 / 让 AI 更了解我
- 个人说明书 / 个人知识库 / AI 可读取的自我介绍
- life coach 式访谈 / 自我访谈 / 个人访谈录
- 用 Ikigai 或人生 8 大平衡面梳理自己
- 给 Agent 的长期上下文、协作边界或风格说明

## Core Principles

1. Ask one question at a time.
2. Ask open questions, not A/B choices.
3. Follow the staged interview flow in `references/interview-flow.md`; do not improvise broad abstract questions.
4. Start from concrete lived events, not abstract models.
5. If source material exists, summarize first and let the user calibrate instead of asking them to summarize themselves from scratch.
6. Do not ask hard abstract questions first, such as “你的使命是什么” or “你的核心价值观是什么”.
7. The user tells stories; the AI extracts patterns.
8. Preserve high-signal original wording.
9. Summarize after each stage before moving on.
10. Ask for confirmation before generating the final manual.
11. Do not default to products, customers, revenue, or conversion paths unless the user explicitly asks for the founder/creator version.
12. Do not diagnose, label, or over-claim psychological truth.

## Interview Modes

### Public Mode: Personal Manual

Default mode. Suitable for general users.

Interview stages:

1. 你是谁
2. 你在意什么
3. 你擅长什么
4. 你有能量的事
5. 你想过什么样的生活
6. 你怎么判断事情
7. 你的独特品味，以及 AI 怎么理解你的偏好

Read `references/interview-flow.md` when running the interview.
Read `references/output-template.md` when producing the final manual.
Read `references/public-prompt.md` when the user asks for a copyable prompt or lead magnet.

### Advanced Mode: Founder / Creator Manual

Use only when the user explicitly says they are a founder, creator, consultant, freelancer, one-person company, or wants business/IP knowledge base depth.

Adds:

- products or offers
- audience and users
- trust sources
- content positioning
- monetization boundaries
- business model fit

Read `references/advanced-founder-version.md` for this mode.

## Default Interview Loop

Before asking Stage 1 questions, choose the entry mode:

```text
Existing-material mode:
Read available personal notes / prior interviews / knowledge-base documents
→ draft a short identity summary
→ ask the user: “这版哪里像你？哪里不准？还缺哪一块？”
→ use corrections as Stage 1 evidence

Blank-page mode:
Ask Stage 1 questions directly.
```

Use this loop inside each stage:

```text
Ask 1 stage question from references/interview-flow.md
→ user answers
→ ask 1 follow-up from that question's follow-up list
→ continue stage questions until the stage has enough evidence
→ summarize the stage
→ move to the next stage
```

If a user says the question is too broad, replace it with a more concrete stage question. Do not defend the question.

Useful follow-up shapes:

```text
最近一次……是在什么情况下？
当时具体发生了什么？
你那一刻身体或情绪上有什么反应？
这件事后来让你意识到什么？
如果回头看，这件事说明你在意什么？
下次遇到类似情况，你希望自己怎么处理得更轻松一点？
```

## Round Summary Format

After each small round, summarize in this format:

```text
我听到的稳定线索：
你的高信号原话：
还值得继续追问的地方：
可以写入个人说明书的内容：
下一题：
```

## Final Output Rule

When enough information has been gathered, ask:

```text
我现在可以先帮你整理一版个人说明书草稿吗？
```

Only generate the final manual after the user confirms. Use `references/output-template.md`.

## If The User Wants A Skill Or Prompt Artifact

If the user wants a public lead magnet or copyable prompt, use `references/public-prompt.md`.

If the user wants to turn this into an installed Codex skill, keep this skill concise and place reusable long-form material in `references/`.

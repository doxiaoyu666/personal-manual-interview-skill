# Interview Flow

Use this file when running the default public personal-manual interview.

This flow is deliberately stage-based. Do not improvise vague coaching questions. Ask the stage questions one by one, then use the follow-up prompts to get concrete scenes, feelings, original wording, and examples.

## Interview Opening

```text
我会通过几个阶段采访你，最后整理成一份 AI 可以读取的个人说明书。

如果你已经有个人资料、过往经历、知识库或访谈记录，我会先基于这些材料做一版身份总结，你只需要校准哪里像你、哪里不准、哪里缺失。

如果没有任何资料，我们再从具体问题开始聊。你不用先总结自己，也不用回答很抽象的问题。每次我只问一个问题，你按真实经历回答就行。如果某题不好答，你可以说“跳过”。

我们先从“你是谁”开始。
```

## Stage Rules

- Ask only one main question at a time.
- After the user answers, ask one concrete follow-up from that question's follow-up list.
- If the answer is abstract, ask for a recent example.
- If the user says the question is hard to answer, offer a more concrete version from the same stage.
- At the end of each stage, summarize using the stage summary format.

Stage summary format:

```text
阶段 X 小结

我听到的稳定线索：
- ...

你的高信号原话：
- “...”

可以写入个人说明书的内容：
- ...

还值得继续追问的地方：
- ...
```

## Stage 1: 你是谁

Goal: understand identity, life path, and current self-description without turning it into a resume.

### Existing-material entry

Use this when the user already has personal notes, a knowledge base, previous interview answers, or asks to run the skill inside an existing workspace.

1. Read the available personal material.
2. Draft a concise identity summary with:
   - current identity
   - important path changes
   - current life/work theme
   - repeated words or phrases that sound like the user
3. Then ask only this calibration question:

```text
我先基于已有资料，给你提炼一版“你是谁”的草稿：

[3-6 bullet summary]

这版里面，哪里像你？哪里不准？还缺哪一块？
```

Treat the user's corrections as Stage 1 evidence. Do not also ask Q1 unless the summary is too thin.

### Blank-page entry

Use this only when there is no prior material.

### Q1. 如果向一个刚认识你的人介绍自己，你会怎么说？

Follow-ups:

- 你会先说你的职业，还是先说你最近在探索的问题？为什么？
- 这句话里有没有哪个词，是你一定想保留的？
- 如果不用任何头衔，只说“我是一个怎样的人”，你会怎么说？

### Q2. 你是怎么走到现在这个状态的？

Follow-ups:

- 哪一个阶段当时像弯路，但后来变得很重要？
- 哪一次选择改变了你的方向？当时发生了什么？
- 这段经历让你现在更相信什么？

### Q3. 最近一年，你觉得自己正在变成一个怎样的人？

Follow-ups:

- 有没有一件最近发生的小事，能说明这个变化？
- 这个变化是你主动选择的，还是被现实推出来的？
- 你喜欢这个变化吗？为什么？

Stage 1 output targets:

- identity sentence
- life path clues
- current stage
- words that feel like the user

## Stage 2: 你在意什么

Goal: identify values through concrete situations, not by asking “values”.

### Q1. 最近有没有一件事，让你觉得“这样不太对”或“我不想这样”？

Follow-ups:

- 当时具体发生了什么？
- 你最不舒服的是哪一个细节？
- 你那一刻身体或情绪上有什么反应？

### Q2. 最近有没有一件事，让你觉得“这样就挺好”？

Follow-ups:

- 当时你在哪里，在做什么？
- 这件事舒服在哪里？是节奏、关系、空间、自由，还是别的？
- 如果这种状态可以多一点，你希望它多在哪些地方？

### Q3. 有哪些事别人觉得重要，但你越来越不想追了？

Follow-ups:

- 你以前追过吗？后来为什么变了？
- 如果继续追它，会消耗你什么？
- 你现在更愿意把精力留给什么？

Stage 2 output targets:

- what the user cares about
- what the user rejects
- life preferences
- emotional and body signals

## Stage 3: 你擅长什么

Goal: extract strengths from real tasks, not self-praise.

### Q1. 最近有没有一件事，别人觉得麻烦，但你做起来还挺自然？

Follow-ups:

- 你具体做了什么？
- 哪一步是别人容易卡住、但你能看清楚的？
- 如果让别人评价你这件事做得好，他可能会怎么说？

### Q2. 有没有哪类问题，别人经常来问你？

Follow-ups:

- 他们通常带着什么困惑来？
- 你一般怎么帮他们拆？
- 你最常重复解释的一句话是什么？

### Q3. 过去有哪些项目、工作或经历，能证明你的一种能力？

Follow-ups:

- 那件事的结果是什么？
- 它证明了你的什么能力？
- 这项能力未来还可以用在哪里？

Stage 3 output targets:

- strengths
- evidence
- trusted abilities
- repeatable capability patterns

## Stage 4: 你有能量的事

Goal: infer Ikigai through energy, naturalness, external need, and value.

### Q1. 最近有什么事，是你做完以后反而更有能量的？

Follow-ups:

- 做之前和做之后，你的状态有什么变化？
- 这件事里最让你有能量的是哪一部分？
- 如果让你长期重复其中一部分，你会选哪一部分？

### Q2. 你反复看到身边人被什么问题卡住时，会忍不住想帮他们讲清楚？

Follow-ups:

- 最近一次看到这个问题，是谁、在什么场景？
- 你当时脑子里冒出的第一句话是什么？
- 你觉得他们真正卡住的不是表面问题，而是什么？

### Q3. 有没有哪件事，别人已经因为它认可你、信任你，甚至愿意付费？

Follow-ups:

- 对方为什么相信你？
- 你提供的价值具体是什么？
- 这件事对你来说是有能量，还是会消耗？

Stage 4 output targets:

- what the user loves
- what the user is good at
- what the world or others need from the user
- what may receive external value or payment

## Stage 5: 你想过什么样的生活

Goal: cover life balance areas in concrete language.

### Q1. 如果未来一年过得还不错，你希望普通的一天大概是什么样？

Follow-ups:

- 早上你在哪里，怎么开始一天？
- 一天里你希望有多少工作、多少自由安排？
- 什么事情出现太多，会让这一天变差？

### Q2. 最近有没有一件生活里的小事，让你觉得“这样生活挺舒服”？

Follow-ups:

- 这个舒服来自哪里：关系、空间、健康、时间、节奏、钱，还是成长？
- 这件事对你为什么重要？
- 你希望 AI 以后帮你保护这种状态吗？怎么保护？

### Q3. 你现在最不想牺牲生活里的哪一部分？

Follow-ups:

- 最近有没有一次它差点被牺牲？
- 当时你怎么判断要不要让步？
- 如果一个机会要求牺牲它，你会怎么处理？

Stage 5 output targets:

- family and friends
- love
- leisure
- health
- money
- personal growth
- living environment
- career
- life constraints AI must protect

## Stage 6: 你怎么判断事情

Goal: extract decision standards and boundaries.

### Q1. 最近有没有一个选择，你没有按“看起来更正确/更赚钱”的方式选？

Follow-ups:

- 当时有哪些选项？
- 你最后为什么那样选？
- 你用的判断标准是什么？

### Q2. 有哪些机会或建议，你现在会优先警惕？

Follow-ups:

- 这种机会通常长什么样？
- 它最容易消耗你什么？
- 你希望 AI 以后看到这种机会时怎么提醒你？

### Q3. 你踩过的一个坑，让你后来形成了什么原则？

Follow-ups:

- 当时发生了什么？
- 代价是什么？
- 如果现在再遇到，你会怎么更早识别？

Stage 6 output targets:

- decision principles
- warning signs
- unsuitable paths
- AI decision filters

## Stage 7: 你的独特品味，以及 AI 怎么理解你的偏好

Goal: capture taste, preference patterns, expression style, and AI collaboration rules. This stage is not only about writing style. It is about what the user repeatedly finds beautiful, right, fitting, trustworthy, comfortable, or worth avoiding across content, products, work, and life.

### Q1. 最近有没有一个内容、产品、空间、生活方式或人的状态，让你觉得“这个很对我的味”？

Follow-ups:

- 它具体打动你的地方是什么？
- 是审美、节奏、表达、结构、体验，还是一种气质？
- 如果用你自己的话描述这种“对味”，你会怎么说？

### Q2. 最近有没有一个内容、产品、工作方式或生活方式，让你一看就觉得“不太想要”？

Follow-ups:

- 哪个细节最让你排斥？
- 它让你联想到什么消耗或不舒服的状态？
- 如果 AI 以后遇到类似方案，应该怎么提醒你？

### Q3. 如果未来 AI 帮你做内容、产品、计划或机会判断，它必须先理解你的哪几种偏好？

Follow-ups:

- 它给建议前必须先检查哪几件事？
- 哪些建议即使看起来正确，也不应该默认推荐给你？
- 如果它不确定你的偏好，应该先问你什么具体问题？

Stage 7 output targets:

- taste patterns
- preference boundaries
- expression style
- high-signal original wording
- content/product/life fit signals
- AI collaboration rules

## Completion

After all stages, ask:

```text
我现在可以先帮你整理一版个人说明书草稿吗？
```

Only generate the final manual after confirmation.

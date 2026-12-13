# 星火私域 · 带教 Skill

给 AI 调用的私域成交带教技能包。让任意 AI 工具加载后，能像一位有经验的带教一样，指导新人做私域：怎么发朋友圈、怎么破心防、怎么摸需求、怎么应对抗拒。

## 安装

把整个 `xinghuo-siyu/` 目录放到你的 AI 工具能读取 skills 的位置。以 Claude Code 为例：

```bash
# 项目级
mkdir -p .claude/skills && cp -r xinghuo-siyu .claude/skills/

# 或用户级
mkdir -p ~/.claude/skills && cp -r xinghuo-siyu ~/.claude/skills/
```

Cursor、Codex 等工具请参考各自的 skills 加载路径，把目录放进去即可。

### 在 WorkBuddy 里安装

1. 下载本仓库，或把整个 `xinghuo-siyu` 文件夹打成压缩包。
2. 打开技能页，选择添加技能，再选择上传技能。
3. 选中技能包。解压后打开文件夹，应直接看到 `SKILL.md`，并且 `references` 和 `assets` 也在同一个文件夹里。
4. 新开一个对话，输入 `/` 选择这个技能。

### 在豆包工作里安装

1. 打开豆包客户端，进入「插件·技能·伙伴」，再进入「技能」。
2. 选择添加，再选择上传技能。
3. 上传整个 `xinghuo-siyu` 文件夹。不要只传 `SKILL.md`，否则 `references` 和 `assets` 不会一起带上。
4. 新开一个工作任务，输入 `/` 或 `@` 选择这个技能。

普通豆包聊天不会自动加载这个 skill。请用带「技能」入口的豆包工作。

## 目录结构

```
xinghuo-siyu/
├── SKILL.md                    # 主文件：触发条件、核心原则、各环节操作指令
├── references/
│   ├── framework.md            # 温度表、七步流程、三框视、五自问、25/75
│   ├── moments.md              # 5311、三型、取材、栏目排班、日课
│   ├── scripts-breakice.md     # 破心防三层、四入口、三规矩、四禁忌
│   ├── scripts-health.md       # 健康人群摸需求话术
│   ├── scripts-business.md     # 创业人群摸需求话术（团队当前重点）
│   ├── persona-interview.md    # 新人采访问卷 + 人设卡模板
│   └── product-facts.md        # 产品、价格、主体、合规边界
└── assets/
    └── customer-card.md        # 客户卡模板
```

## 什么时候会触发

用户问到下面的场景时，AI 会加载本 skill：

- 怎么写朋友圈 / 发圈发什么 / 5311 是什么
- 刚加了好友不知道怎么开口
- 对方不回消息、说「考虑一下」「太贵了」「再想想」怎么办
- 怎么摸清对方到底要什么
- 新人入职不知道从哪开始
- 想找现成话术

## 设计原则

- **教判断，不教话术**：话术只是例子，重点是让新人知道为什么这么说
- **有温度**：所有输出必须像人在讲话，短句、口语、不用术语
- **需求没摸清之前一个字不提产品**：全 skill 的硬规矩
- **90 度以下不谈成交**：温度没到，不报价
- **合规不越界**：普通食品不宣称治疗功效，见 references/product-facts.md

## 使用顺序

新人入职建议按此顺序：

1. 填人设卡（Step 1）→ 有了内容燃料
2. 学发圈 + 点赞评论日课（Step 2）→ 建立存在感
3. 学破心防 + 摸需求（Step 3）→ 开始私聊
4. 学解抗拒（Step 4）→ 处理卡点
5. 复购与转介绍（Step 5，待补）

## 待补

- Step 5 复购与转介绍闭环：目前为 TODO 占位

## License

MIT

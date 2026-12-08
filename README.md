# ai-personal-profile-public

**公开的脱敏镜像。** 用途：让任何联网 AI 通过一条链接读取我的协作偏好与边界，不必每次手打。

- 给 AI 读的文件：**[`AI-CONTEXT.md`](./AI-CONTEXT.md)**
- 完整档案在**私有**仓库（不公开）。**私有库是正文，本仓库是从正文摘出的脱敏版，可能滞后。**
- 本仓库**不含**姓名、学校与单位、住址、年龄、健康、家庭成员、具体日程与考期。
- ⚠️ **公开仓库任何人可见，也会被搜索引擎索引。** 刻意脱敏就是为了这个代价。

## 链接

| 用途 | 链接 |
| --- | --- |
| 原始文本（最稳，推荐给 AI） | `https://raw.githubusercontent.com/H-M-Kei/ai-personal-profile-public/main/AI-CONTEXT.md` |
| 网页版 | `https://github.com/H-M-Kei/ai-personal-profile-public/blob/main/AI-CONTEXT.md` |

## 怎么用

### 1. 支持联网 / 读链接的 AI（ChatGPT、Claude、Kimi、元宝、豆包等）

把 raw 链接放进第一条消息，例如：

```
请先读取这个链接的内容，它是我的个人档案（协作偏好与边界）：
https://raw.githubusercontent.com/H-M-Kei/ai-personal-profile-public/main/AI-CONTEXT.md

读完只回复「已读取」，不要开始做事，等我下一条问题。
```

「读完只回复已读取」这句是**验证**——它真读了才答得上来；不读也会硬答「已读取」，所以接着追问一句「我禁止你做什么」，能答对才是真读了。

### 2. 不支持读链接的 AI

直接打开 raw 链接，全选复制，粘进对话。内容很短，成本不高。

### 3. 支持「自定义指令 / 项目知识 / 智能体设定」的平台

可以把 `AI-CONTEXT.md` 粘进去一次。但注意：那是该平台**另存的一份副本**，与仓库零联动，仓库更新后要手动重贴。

## 维护约定

- 只改私有库正文 → 再同步到这里，**不要在这里直接改成新的事实**。
- 每次改动更新 `AI-CONTEXT.md` 顶部的「更新日期」。
- 提交信息写清改了什么、为什么。

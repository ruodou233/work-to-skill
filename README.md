# 把活存成 Skill｜Work to Skill

Turn the work you just finished with an AI into a reusable skill.

同一类活，你是不是教了 AI 第三遍？

一份反馈表清洗、一次竞品调研、一套配图流程——第一次你带着 AI 摸出来，第二次它又从头问起。这个 skill 管的就一件事：刚干完一件活，趁着步骤还在，让 AI 把最终做法写成 skill；下次同类活，照着走。

和"总结一下我们刚才做了什么"的区别在最后一步：写完之后，换一个不带这段对话的 AI 审一遍，把不会被用得上的东西删掉。

## 什么时候用

- **刚跑通一套流程**：「把刚才这套做成 skill，以后遇到同类活直接照这个来。」
- **纠正过 AI 好几次才做对**：「这次的最终做法存下来，别再问一遍。」
- **想把它交给别人或留给下个项目**：「这套流程存成能复用的东西。」

## 它管住了什么

写完就让 AI 存，最容易出两种毛病，这个 skill 各有一条规则对着：

- **把过程当经验存进去。** 试过的岔路、放弃的方案、半路改掉的想法，写进去只占下次的上下文，还会把 AI 引向已经证伪的方向。正文只写最终跑通的那条路。
- **把废话当规矩存进去。** 模型本来就会做的、平台提示词已经讲过的、为没发生过的麻烦准备的兜底，写进去不会改变任何一次做法。所以要多一道独立审查：另起一个不带上下文的子代理，只做减法，它标删的默认删。

拿不准时按这条分：通用建议删，这次实测出来的参数和经验留着。子代理看不到你当时的上下文，容易把一条看着啰嗦、其实是踩过坑才定下来的硬约束当成废话。

## 它会产出什么

一份 skill 文件：按真实顺序排的步骤、这次调通的脚本和参数（文件名和路径换成占位），没有过程叙述。

想验它能不能用，开个新会话按触发的那句话试一次，看第一步是不是你写的第一步。

## 装

```bash
npx skills add ruodou233/work-to-skill -g
```

不想用 Node 就手动放：`git clone https://github.com/ruodou233/work-to-skill.git ~/.claude/skills/work-to-skill`（Codex 放 `~/.agents/skills/`），其他工具放它自己的 skill 或规则目录。

## 反馈与作者

这个 skill 我长期维护。如果你有修改方案、发现问题、或者改出了更好的版本，欢迎通过以下任一渠道找到我：

- GitHub：本仓库提 issue 或 PR
- 小红书：错误乱码
- 微信公众号：能工智人错误乱码
- B站：若逗道人

## 相关 Skill 推荐

- [upgrade-audit](https://github.com/ruodou233/upgrade-audit)：把对话里的偏好和踩坑经验沉淀下来，定期检查记忆与 skill，更新过时内容、清理冗余，少教 AI 几遍<br>Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions.
- [cross-review](https://github.com/ruodou233/cross-review)：AI 的活总差一点，总要你擦屁股？让另一家 AI 挑刺复查<br>An agent skill for independent code and design reviews across AI providers.
- [handoff](https://github.com/ruodou233/handoff)：任务聊到一半要换会话，把最终方案写成一份现状文件，新会话接着做<br>Hand off an in-progress task to a fresh agent session.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

## License

MIT

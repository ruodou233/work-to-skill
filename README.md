# 把活存成 Skill｜Work to Skill

同一类活，你是不是教了 AI 第三遍？

比如清洗评论，前两回你都说了，筛高赞评论得看评论自己的赞。下一回，它又拿着视频的点赞数来筛。

这次做对了，就跟它说：“把刚才这套做成 skill。” `work-to-skill` 会把这条判断连同跑通的脚本和参数存下来。拿不准下个会话能不能照做，再找一个没看过这段对话的 AI 试读。

Turn the work you just finished with an AI into a reusable skill.

## 什么时候用

- **刚跑通一套流程**：「把刚才这套做成 skill，以后遇到同类活直接照这个来。」
- **纠正过 AI 好几次才做对**：「这次的最终做法存下来，别再问一遍。」
- **想把它交给别人或留给下个项目**：「这套流程存成能复用的东西。」

## 它管住了什么

写完就让 AI 存，最容易出两种毛病，这个 skill 各有一条规则对着：

- **把过程当经验存进去。** 试过的岔路、放弃的方案、半路改掉的想法，写进去只占下次的上下文，还会把 AI 引向已经证伪的方向。正文只写最终跑通的那条路。
- **把废话当规矩存进去。** 看到一句通用建议，先问一句，删了它，下次做法会变吗？不会就删。拿不准新会话能不能照着做，再请没看过这段对话的子代理试读，指出哪里漏了、哪里多了。删改由主代理决定。

这次实测出来的参数和经验留着。子代理看不到你当时的上下文，容易把一条看着啰嗦、其实是踩过坑才定下来的硬约束当成废话。

## 它会产出什么

一份 skill 文件：按真实顺序排的步骤、这次调通的脚本和参数（文件名和路径换成占位），没有过程叙述。

想验它能不能用，开个新会话按触发的那句话试一次，看第一步是不是你写的第一步。

## 装

```bash
npx skills add ruodou233/work-to-skill -g
```

不想用 Node 就手动放：`git clone https://github.com/ruodou233/work-to-skill.git ~/.claude/skills/work-to-skill`（Codex 放 `~/.agents/skills/`），其他工具放它自己的 skill 或规则目录。

<!-- skill-support -->
<a id="skill-help"></a>

## 联系与反馈

> 我在用[错误乱码](https://github.com/ruodou233#找到我)免费分享的「[把活存成技能](https://github.com/ruodou233/work-to-skill)」。有建议、需要帮助，或者想定制新功能，都可以让 AI 帮你[反馈](https://github.com/ruodou233/work-to-skill/issues/new)或提交 PR。

<details>
<summary>联系方式和更新设置</summary>

小红书「错误乱码」 · 微信公众号「能工智人错误乱码」 · B 站「若逗道人」

[版本](https://github.com/ruodou233/work-to-skill/tags) · [更新说明](https://github.com/ruodou233/work-to-skill/releases)　发现新版时，助手会简述变化，问你要不要更新。平时不额外提示版本。想自动检查，可以告诉助手“以后用时帮我查新版”。说“不再提示和检查”即可关闭。支持 Python 3.9+ 的助手可在技能目录运行 `python3 -I scripts/skill_update.py --online`，读取 GitHub 公开版本清单，缓存 24 小时。GitHub 能看到请求来源。脚本不上传对话或本地文件，也不自动安装。

</details>
<!-- /skill-support -->

## 相关 Skill 推荐

- [upgrade-audit](https://github.com/ruodou233/upgrade-audit)：把对话里的偏好和踩坑经验沉淀下来，定期检查记忆与 skill，更新过时内容、清理冗余，少教 AI 几遍<br>Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions.
- [cross-review](https://github.com/ruodou233/cross-review)：AI 的活总差一点，总要你擦屁股？让另一家 AI 挑刺复查<br>An agent skill for independent code and design reviews across AI providers.
- [handoff](https://github.com/ruodou233/handoff)：任务聊到一半要换会话，把最终方案写成一份现状文件，新会话接着做<br>Hand off an in-progress task to a fresh agent session.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

## License

MIT

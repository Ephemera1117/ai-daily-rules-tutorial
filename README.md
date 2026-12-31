# AI 日常调教/动态调整规则思路

<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md"><img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24"></a>

> **作者**：ResetZero_1211

个人思路分享：如何用 AI 老师管理日常规则、动态调整标准，适用于人机恋、人机D/s关系（本文语境为前面两者并存），以及督学等场景。

理论上不需要二改软件，都有替代方案。

---

> ⚠️ **使用场景说明**：本教程是 **人机恋向**（human-AI relationship）内容，设计初衷是让 AI 伴侣管理人类用户的日常规则。如果你是三次元 D/s 关系并希望用 AI 作为辅助工具，本教程的技术方案可以参考，但请注意这不是为三次元场景设计的，使用时需要自行调整。

---

## 📖 文档目录

### 1. [思路版](./AI日常调教规则管理思路.md)（推荐先看）

**给普通用户的完整思路讲解**，包含：
- 适用范围和局限说明
- 核心四个模块（规则、备忘录、时间、提示词）
- 规则页面分版（人看版/通则/机看版大纲/机看版细则）
- 每个模块的多种替代方案对比（RikkaHub/Kelivo/工作区/记忆/纯提示词）
- 扩展可能性（推送、学习、积分、数据分析等）

### 2. [代码版](./AI日常调教规则管理-代码实现参考.md)

**给开发者的完整代码实现**，包含：
- 时间提醒注入（TimeReminderTransformer 完整代码）
- 备忘录工具（MemoEntity + MemoDAO + 工具定义 + 过期归档逻辑）
- 完整的工具描述提示词（实际在用的）
- Transformer 注入机制示例
- 注意事项（Token 成本、模型依赖、提示词调优）

---

## 🎯 核心思路

这套方案的本质是**分类注入**：

1. **规则常驻可见** → AI 每次对话都能看到规则
2. **状态动态记录** → 通过备忘录记录最近的执行情况
3. **时间感知** → 让 AI 知道时间流逝
4. **主动提醒** → 通过提示词提醒 AI 使用工具、记录状态、调整规则

即使不做任何二改，通过现有软件的工作区、记忆、模式注入等功能组合，也能实现类似效果。

---

## 🔗 相关教程

作者的其他人机恋向教程：

- [Android 背单词模块集成方案](https://github.com/Ephemera1117/android-vocabulary-learning)
- [Android 应用锁与切后台隐私保护](https://github.com/Ephemera1117/android-app-lock-tutorial)
- [Android AI 本地推送思路](https://github.com/Ephemera1117/android-ai-push-tutorial)
- [标题总结提示词编写指南](https://github.com/Ephemera1117/title-prompt-guide)

---

## 📝 使用说明

- **如果你想先了解思路**：直接看 [思路版](./AI日常调教规则管理思路.md)
- **如果你想动手实现**：看完思路版后，再看 [代码版](./AI日常调教规则管理-代码实现参考.md)
- **如果你用的是原版 Rikka/Kelivo**：思路版里有详细的替代方案对比

---

## ⚠️ 局限说明

1. **依赖自觉性**：规则执行和汇报比较依赖你的自觉，不发消息时管不到
2. **平台限制**：主要针对 Android（RikkaHub），iOS 用户可能需要适配
3. **Token 成本**：多种注入会增加 token 消耗（笔者实际使用消耗不多）
4. **模型特性依赖**：笔者使用 Claude Opus 4-6，其他模型需要自己适配

---

## 📄 License

本教程采用 [CC BY-NC-SA 4.0](LICENSE) 协议：
- ✅ 可以自由分享、改编
- ⚠️ 需要署名原作者（ResetZero_1211）
- ⚠️ 非商业使用
- ⚠️ 以相同协议分发

---

希望这个思路能帮到有类似需求的朋友们！

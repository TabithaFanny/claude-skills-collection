# Claude Code Skills Collection

这是一个统一的 Claude Code 自定义 skills 仓库，包含 5 个中文场景优化的 skills，涵盖学术写作、比赛计划书、公众号创作、代码审查和 Vibe Coding 全流程。

## 📦 包含的 Skills

### 1. research-writing
**科研论文写作助手** — 提供 30+ Prompt 模板覆盖论文写作全流程

**功能：**
- 论文润色、翻译、文献综述
- 摘要、引言、方法章节撰写
- 回复审稿人意见
- 基金申请、研究计划
- 学术演讲 PPT、LaTeX 编辑
- 学术图表、实验结果分析
- 模拟审稿、去 AI 味
- 文献对比、找研究空白

**触发词：** 论文写作、润色、翻译、文献综述、摘要、引言、方法章节、回复审稿人、基金申请、研究计划、学术演讲 PPT、LaTeX 编辑、学术图表、实验结果分析、模拟审稿、去 AI 味、文献对比、找研究空白、论文大纲

**原始仓库：** https://github.com/alfonso0512/research-writing-skill

---

### 2. competition-proposal-writing
**比赛计划书写作助手** — 六阶段架构：项目主档→Research补证据→分析稿→成稿→Review修订→统稿可视化

**功能：**
- 大创计划、挑战杯、创青春、互联网+
- 商业计划书、路演、答辩
- 融资计划、财务预测
- 市场分析、竞品分析
- 配图、格式调整

**触发词：** 大创计划、挑战杯、创青春、互联网+、商赛、商业计划书、路演、答辩、融资计划、财务预测、市场分析、竞品分析、配图、格式调整

**原始仓库：** https://github.com/TabithaFanny/competition-proposal-writing-skill

---

### 3. wechat-writer
**HelloTalk 公众号内容创作 workflow**

**功能：**
- 做选题
- 写文章
- 润色
- 审核
- 发布检查

**触发词：** 公众号、选题、写文、润色、审核、发布

---

### 4. codex-review
**OpenAI Codex 代码审查**

调用 OpenAI Codex 进行代码审查，提供专业的代码质量分析和改进建议。

**触发词：** codex审查、codex review、让codex审一下、用codex审查代码

---

### 5. vibe-coding
**Vibe Coding 全流程技能** — 规划驱动的 AI 结对编程方法论

**功能：**
- 需求分析
- 架构设计
- 代码审查
- 规划驱动开发

**触发词：** vibe、规划、plan、需求分析、架构设计、代码审查

---

## 🚀 安装方法

### 方法 1：克隆整个仓库
```bash
cd ~/.claude/skills
git clone https://github.com/TabithaFanny/claude-skills-collection.git temp
mv temp/* .
rm -rf temp
```

### 方法 2：单独安装某个 skill
```bash
cd ~/.claude/skills
git clone https://github.com/TabithaFanny/claude-skills-collection.git temp
mv temp/research-writing .
rm -rf temp
```

### 方法 3：手动下载
1. 下载本仓库的 ZIP 文件
2. 解压后将需要的 skill 文件夹复制到 `~/.claude/skills/`
3. 重启 Claude Code

---

## 🔗 第三方推荐 Skills

以下是社区优秀的第三方 skills，可以配合使用：

### claude-skills (PRD 生成器)
**功能：** 生成产品需求文档（PRD）
**仓库：** https://github.com/KielRN/claude-skills
**安装：**
```bash
cd ~/.claude/skills
git clone https://github.com/KielRN/claude-skills.git
```

### pua (大型插件系统)
**功能：** 全面的 Claude Code 增强插件系统
**仓库：** https://github.com/tanweai/pua
**安装：**
```bash
cd ~/.claude/skills
git clone https://github.com/tanweai/pua.git
```

### humanizer (去 AI 味)
**功能：** 移除 AI 生成文本的痕迹，让文本更自然
**仓库：** https://github.com/blader/humanizer
**安装：**
```bash
cd ~/.claude/skills
git clone https://github.com/blader/humanizer.git
```

### opencli (通用 CLI)
**功能：** 支持 65+ 网站和桌面应用的通用命令行接口
**仓库：** https://github.com/jackwener/opencli
**安装：**
```bash
npm install -g @jackwener/opencli
```

---

## 📚 官方 Claude Code Skills

以下是 Claude Code 内置的官方 skills（无需安装）：

- **brainstorming** — 创意工作前的需求探索
- **coding-router** — 编码任务路由，自动选择最优模型
- **systematic-debugging** — 系统化调试
- **test-driven-development** — TDD 流程
- **subagent-driven-development** — 子代理驱动开发
- **executing-plans** — 执行书面实现计划
- **dispatching-parallel-agents** — 并行处理独立任务
- **using-git-worktrees** — 创建隔离的 git worktree
- **requesting-code-review** — 请求代码审查
- **receiving-code-review** — 接收代码审查反馈
- **finishing-a-development-branch** — 完成开发分支
- **find-docs** — 检索权威技术文档
- **keybindings-help** — 自定义键盘快捷键

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你创建了新的 skill，欢迎提交到本仓库。

---

## 📄 许可证

MIT License

---

## 🙏 致谢

感谢 Claude Code 社区的所有贡献者！

特别感谢：
- [@alfonso0512](https://github.com/alfonso0512) - research-writing
- [@KielRN](https://github.com/KielRN) - claude-skills
- [@tanweai](https://github.com/tanweai) - pua
- [@blader](https://github.com/blader) - humanizer
- [@jackwener](https://github.com/jackwener) - opencli

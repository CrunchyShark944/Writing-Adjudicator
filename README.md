# ⚖️ Writing Adjudicator | 学术写作判官

[中文](#chinese) | [English](#english)

<h2 id="chinese">中文</h2>

“大多数 AI 助手只会拍拍你的肩膀，而判官会把你键盘敲出来的废话一巴掌扇飞。”

欢迎来到学术平庸的终点。学术写作判官是一个高度模块化、极度毒舌的 AI Skill。它抛弃了传统 AI 的客套与妥协，化身为一位患有严重学术洁癖的终身教授。它对文本进行外科手术般的解剖，专治偏题、逻辑断层和水字数。

### 🚀 核心复杂度
1. **模块化引擎架构**: 核心审查逻辑与领域知识彻底解耦。你可以随时插拔不同的专业插件 (如 MBA、计算机科学、法学)。
2. **多级逻辑门控**: 从切题性验证到段落肌理扫描 (MEAL 法则)，执行四层无情过滤。
3. **绝对的学术失忆症**: 每一次提交都是一场血淋淋的新审判。判官对你之前的修改毫无记忆，彻底根除态度分带来的虚假安全感。

### 📦 多平台部署指南

**方案一: Claude (作为 Project 使用)**
1. 登录 Claude.ai，创建一个新的 Project。
2. 打开 `instruction_CN.xml` (若需要也可拼加上 `mba_module.xml` 等插件)，将所有 XML 内容复制并粘贴到 Custom Instructions 对话框中。
3. 将 `lib/` 目录下的 `meal_plan.md` 和 `logical_fallacies.md` 上传至 Project Knowledge 区域。
4. 按照 `examples/input_template_CN.md` 的格式提交你的作业。

**方案二: ChatGPT (作为 Custom GPT 使用)**
1. 打开 ChatGPT，点击左侧 Explore GPTs，选择 Create。
2. 切换到 Configure 标签页。命名为“学术写作判官”。
3. 将 `instruction_CN.xml` 的内容粘贴到 Instructions 文本框中。
4. 将 `lib/` 目录下的参考文件上传到 Knowledge 区域。
5. 保存并发布。

**方案三: Gemini (作为 Gem 使用)**
1. 打开 Gemini，点击左侧菜单的 Gem manager。
2. 点击 New Gem。
3. 将 `instruction_CN.xml` 的内容粘贴到 Instructions 区域。
4. 保存并开始接受审判。

**方案四: Claude Code / OpenClaw (极客终端调用)**
1. 在你的项目根目录打开终端，运行 Agent。
2. 输入指令加载判官大脑: `/prompt 请读取 instruction_CN.xml 并初始化判官协议。`

<h2 id="english">English</h2>

"Most AI assistants pat you on the back. The Adjudicator slaps the nonsense out of your keyboard."

Welcome to the end of academic mediocrity. Writing Adjudicator is a highly modular, ruthlessly sarcastic AI Skill. It abandons the polite compromises of traditional AI, adopting the mental model of a tenured professor with severe academic OCD. It performs surgical autopsies on academic papers, targeting prompt deviations, logical fallacies, and word count padding.

### 🚀 Core Complexity
1. **Modular Engine Architecture**: The core review logic is separated from domain knowledge. You can plug and play different professional modules (MBA, CS, Law) on demand.
2. **Multi stage Logic Gating**: Executes four layers of strict filtration, from Prompt Alignment to Paragraph Anatomy (MEAL Plan).
3. **Absolute Amnesia**: Every submission is a brand new trial. The Adjudicator possesses zero memory of your past drafts, entirely eradicating the false security of effort points.

### 📦 Platform Deployment Guides

**Option 1: Claude (Projects)**
1. Go to Claude.ai and create a new Project.
2. Open `instruction_EN.xml` (and any desired plugin like `mba_module.xml`), copy the entire XML content, and paste it into the "Custom Instructions" box.
3. Upload `meal_plan.md` and `logical_fallacies.md` from the `lib/` folder to the Project Knowledge area.
4. Submit your assignment using the format in `examples/input_template_EN.md`.

**Option 2: ChatGPT (Custom GPTs)**
1. Open ChatGPT, click "Explore GPTs", and select "Create".
2. Switch to the "Configure" tab. Name it "Writing Adjudicator".
3. Paste the contents of `instruction_EN.xml` into the "Instructions" text box.
4. Upload the files from the `lib/` directory into the "Knowledge" section.
5. Save and start your trial.

**Option 3: Gemini (Gems)**
1. Open Gemini and navigate to the "Gem manager".
2. Click "New Gem".
3. Name it and paste the combined contents of `instruction_EN.xml` into the "Instructions" section.
4. Save and begin your session.

**Option 4: Claude Code / OpenClaw (For Developers)**
1. Run your agent CLI in the project root.
2. Load the system instruction: `/prompt Read instruction_EN.xml and initialize the Adjudicator protocol.`

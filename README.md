<img src="./assets/ridge.svg" width="100%" alt="FanYihu · 后端开发与 AI Agent">

[English](https://github.com/FanYihu/FanYihu/blob/main/README.en.md) · [全部仓库](https://github.com/FanYihu?tab=repositories) · [开源贡献](https://github.com/search?q=author%3AFanYihu+is%3Amerged+is%3Apublic&type=pullrequests)

你好，我是 **FanYihu**。我用 Java 和 Python 做后端开发，最近在从零写一个编程 Agent。我最想弄清楚的是，**当 Agent 在第十步出错时，能不能从第九步接着跑？**

### 正在做的项目

**[MiCode](https://github.com/FanYihu/MiCode)**　`Python`　`MCP`  
从一个能调用工具的循环开始，逐步加入记忆、权限检查和检查点。现在可以回放一次会话，查看每一步用了什么工具、得到了什么结果。

**[AI Quote Bot](https://github.com/FanYihu/ai-quote-bot-langgraph)**　`LangGraph`　`FastAPI`  
客户用几句话描述业务，Agent 追问缺失的信息。审核人日和费用交给规则引擎计算，方便逐项核对报价。这里还有[早期版本](https://github.com/FanYihu/ai-quote-bot)。

**[Paper Format Skill](https://github.com/FanYihu/paper-format-skill)**　`DOCX`　`PDF`  
把论文模板里的页边距、标题层级和参考文献缩进提取成规则，应用到 Word 文档，再生成一份核查报告。

### 在 LangGraph4j 合并的两个改动

- **[修复状态丢失 · #448](https://github.com/langgraph4j/langgraph4j/pull/448)**　Java 里的 `"FB"` 和 `"Ea"` 哈希值相同。我用这对字符串复现了误去重，修正相等性判断，并补上回归测试。
- **[编写 Corrective RAG 教程 · #472](https://github.com/langgraph4j/langgraph4j/pull/472)**　检索结果不够相关时，如何改写问题、转向网页搜索？这份可运行的 Notebook 展示了每个分支，也附上了对应的测试。

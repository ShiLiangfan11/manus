# OpenManus LangGraph Agent

本项目使用 LangGraph 框架实现了一个模拟 OpenManus 的 AI Agent 循环，集成了三层工具调用（Function Calling）机制。

## 架构概览

Agent 遵循 **React (Reasoning and Acting)** 循环，通过 LangGraph 的状态机实现：

1.  **状态 (AgentState)**：管理对话历史、用户输入、LLM 输出和工具结果。
2.  **节点 (Nodes)**：
    *   `call_llm`：调用 LLM 进行推理和工具选择。
    *   `call_tool`：执行 LLM 建议的工具。
3.  **边 (Edges)**：条件边 `should_continue` 控制循环：
    *   LLM -> Tool (如果需要工具)
    *   LLM -> END (如果给出最终答案)
    *   Tool -> LLM (工具执行完毕，返回结果给 LLM)

## 三层工具调用

| 层级 | 工具名称 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| **第1层** | `file_read`, `file_write`, `shell_exec`, `search_info` | 原子化的基础工具，直接暴露给 LLM。`shell_exec` 是第2层的入口。 | `file_write(path='/tmp/data.txt', content='...')` |
| **第2层** | **沙箱工具** | 通过调用第1层的 `shell_exec` 间接调用预装的命令行工具。 | `shell_exec(command='manus-md-to-pdf input.md output.pdf')` |
| **第3层** | `code_exec` | 用于执行任意 Python 代码，实现复杂逻辑、数据处理或 API 调用。 | `code_exec(code='print(123 * 456)')` |

## 运行项目

### 1. 依赖安装

```bash
# 确保在项目根目录 /home/ubuntu/openmanus_langgraph
sudo pip3 install langgraph langchain langchain-openai pydantic
```

### 2. 执行主程序

主程序 `main.py` 包含四个示例，演示了 Agent 如何使用不同层级的工具。

```bash
python3 main.py
```

### 3. 预期输出

程序将依次运行四个示例，您将看到 LangGraph 状态流的详细输出，包括 LLM 的思考、工具调用和最终结果。

**注意**：本项目使用 `gpt-4.1-mini` 模型，并依赖 `OPENAI_API_KEY` 环境变量。在沙箱环境中，这些已自动配置。


ssss
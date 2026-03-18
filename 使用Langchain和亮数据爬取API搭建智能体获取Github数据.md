# 使用Langchain和亮数据爬取API搭建智能体获取Github数据

## Langchain基础

#### 1. **LLMs（语言模型）**

- **功能：**
   语言模型（LLMs）是Langchain的基础构建块，它可以帮助执行各种自然语言处理任务，如文本生成、文本总结、翻译等。

- **示例代码：**

  ```python
  from langchain.llms import OpenAI
  
  # 初始化OpenAI语言模型
  llm = OpenAI(api_key="your-api-key")
  
  # 使用语言模型生成文本
  prompt = "请简要介绍Langchain框架。"
  response = llm(prompt)
  print(response)
  ```

  这段代码展示了如何使用OpenAI语言模型生成文本。

#### 2. **Chains（链条）**

- **功能：**
   Chains 是一系列按顺序执行的操作，它将多个组件（如LLMs、工具、API等）组合起来，形成一个有序的执行流程。

- **示例代码：**

  ```python
  from langchain.chains import LLMChain
  from langchain.prompts import PromptTemplate
  from langchain.llms import OpenAI
  
  # 创建一个简单的模板
  prompt_template = "请简要总结下面的文本：{text}"
  prompt = PromptTemplate(input_variables=["text"], template=prompt_template)
  
  # 初始化链条
  llm = OpenAI(api_key="your-api-key")
  chain = LLMChain(llm=llm, prompt=prompt)
  
  # 使用链条生成结果
  result = chain.run("Langchain是一个非常实用的框架。")
  print(result)
  ```

  该代码演示了如何创建一个简单的链条来处理文本生成任务。

#### 3. **Agents（智能体）**

- **功能：**
   Agents 是能够根据环境和输入进行决策的实体，通常会选择一系列工具来完成任务。智能体通常用于更复杂的任务，如自动化决策和多步骤的任务。

- **示例代码：**

  ```python
  from langchain.agents import initialize_agent, AgentType
  from langchain.agents import tool
  from langchain.llms import OpenAI
  
  # 定义一个工具
  @tool
  def add_numbers(a: int, b: int) -> int:
      return a + b
  
  # 初始化智能体
  llm = OpenAI(api_key="your-api-key")
  agent = initialize_agent([add_numbers], llm, agent_type=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
  
  # 使用智能体
  result = agent.run("我想知道5加7是多少？")
  print(result)
  ```

  该示例演示了如何定义一个简单的工具并通过智能体来自动执行任务。

#### 4. **Memory（内存）**

- **功能：**
   Memory 允许Langchain在多个步骤之间保持状态。它可以存储并回忆先前的对话或信息，使得语言模型能够进行更具上下文的交互。

- **示例代码：**

  ```python
  from langchain.chains import ConversationChain
  from langchain.memory import ConversationBufferMemory
  from langchain.llms import OpenAI
  
  # 初始化内存
  memory = ConversationBufferMemory()
  
  # 创建会话链条
  llm = OpenAI(api_key="your-api-key")
  conversation_chain = ConversationChain(llm=llm, memory=memory)
  
  # 与模型交互
  response1 = conversation_chain.run("你好，Langchain是什么？")
  response2 = conversation_chain.run("它能做什么？")
  
  print(response1)
  print(response2)
  ```

  这个代码展示了如何在会话中保持上下文，通过内存跟踪对话。

#### 5. **Tools（工具）**

- **功能：**
   工具允许Langchain与外部系统或API进行交互。可以用于搜索、计算、文件读取等操作，增强语言模型的能力。

- **示例代码：**

  ```python
  from langchain.tools import GoogleSearchResults
  from langchain.llms import OpenAI
  
  # 初始化Google搜索工具
  search = GoogleSearchResults()
  
  # 搜索指定关键词
  results = search.run("Langchain")
  print(results)
  ```

  在这个示例中，使用Google搜索工具来获取关于"Langchain"的相关信息。

#### 6. **Document Loaders（文档加载器）**

- **功能：**
   文档加载器用于加载和处理外部文档，如PDF、网页、数据库等，为语言模型提供丰富的上下文信息。

- **示例代码：**

  ```python
  from langchain.document_loaders import PDFMinerLoader
  
  # 加载PDF文件
  loader = PDFMinerLoader("example.pdf")
  documents = loader.load()
  
  # 打印加载的文档内容
  for doc in documents:
      print(doc.page_content)
  ```

  该代码展示了如何使用`PDFMinerLoader`加载PDF文件并提取内容。

## **综合案例：PDF问答系统**

#### 功能

1. 加载PDF文件。
2. 使用 `Memory` 保持用户的对话上下文。
3. 使用 `Chain` 结合 `LLM` 来回答用户的问题。
4. 根据用户的提问，提供从PDF文件中提取的相关信息。

#### 示例代码

```Python
from langchain.chains import LLMChain
from langchain.memory import ConversationBufferMemory
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.document_loaders import PDFMinerLoader
from langchain.chains import ConversationChain

# 1. 加载PDF文件
loader = PDFMinerLoader("example.pdf")
documents = loader.load()

# 2. 初始化LLM（使用OpenAI API）
llm = OpenAI(api_key="your-api-key")

# 3. 创建一个简单的对话模板
prompt_template = """
你将会看到一段来自PDF文档的内容。根据这些内容回答问题。
文档内容：{document_content}
问题：{question}
"""

prompt = PromptTemplate(input_variables=["document_content", "question"], template=prompt_template)

# 4. 创建链条
chain = LLMChain(llm=llm, prompt=prompt)

# 5. 初始化内存来保存对话状态
memory = ConversationBufferMemory()

# 6. 创建对话链
conversation_chain = ConversationChain(llm=llm, memory=memory)

# 7. 与用户交互：回答问题
def ask_question(question):
    # 获取PDF文档内容的摘要
    document_content = "\n".join([doc.page_content for doc in documents[:2]])  # 只取前两页内容
    
    # 通过Chain来生成答案
    answer = chain.run({"document_content": document_content, "question": question})
    
    # 存储对话历史
    response = conversation_chain.run(question)
    
    # 打印生成的答案和对话历史
    print(f"生成的答案：{answer}")
    print(f"对话历史：{response}")

# 用户提问
ask_question("这份文档讲了什么内容？")
ask_question("有没有提到Langchain的优势？")
```

## 使用亮数据爬取API构建基于Langchain智能体

$$
用户问题
   │
   ▼
LangChain Agent
   │
   ├── 普通问题 → LLM直接回答
   │
   └── GitHub仓库URL
          │
          ▼
     调用工具 github_repo_scraper
          │
          ▼
   BrightData Web Scraper API
          │
          ▼
       返回结构化数据
          │
          ▼
        LLM总结输出
$$


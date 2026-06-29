# 🚀 Introduction to LangChain (JavaScript/TypeScript)

> A complete beginner-friendly introduction to **LangChain** with JavaScript/TypeScript examples.

---

# 📖 What is LangChain?

আপনি যদি **AI Chatbot**, **AI Agent**, **RAG (Retrieval-Augmented Generation)**, **Document Q&A**, অথবা **LLM-based Application** তৈরি করতে চান, তাহলে **LangChain** হলো সবচেয়ে জনপ্রিয় Framework গুলোর একটি।

সহজ ভাষায়—

> **LangChain হলো একটি Framework যা Large Language Models (LLMs) ব্যবহার করে Powerful AI Applications তৈরি করা সহজ করে।**

এটি নিজে কোনো AI Model নয়।

বরং OpenAI, Gemini, Claude, Llama-এর মতো বিভিন্ন AI Model-কে একসাথে ব্যবহার করার জন্য একটি Modern Framework।

---

# 🤔 কেন LangChain দরকার?

ধরুন আপনি একটি AI Application বানাতে চান যেখানে—

* User প্রশ্ন করবে
* PDF থেকে তথ্য খুঁজবে
* Database থেকে Data আনবে
* Google Search করবে
* Previous Conversation মনে রাখবে
* Weather API Call করবে
* শেষে AI উত্তর দিবে

এসব নিজে নিজে লিখতে গেলে অনেক Boilerplate Code লিখতে হবে।

LangChain এই পুরো Workflow অনেক সহজ করে দেয়।

---

# ❌ Without LangChain

```text
User
   │
   ▼
Backend
   │
   ▼
OpenAI API
   │
   ▼
PDF Parser
   │
   ▼
Embedding
   │
   ▼
Vector Database
   │
   ▼
Prompt
   │
   ▼
Response
```

সবকিছু আপনাকেই Handle করতে হবে।

---

# ✅ With LangChain

```text
User
   │
   ▼
LangChain
   │
   ├── Prompt
   ├── Memory
   ├── Retriever
   ├── Tools
   ├── Agents
   │
   ▼
LLM
   │
   ▼
Response
```

অনেক Clean এবং Maintainable।

---

# 🧠 LangChain কী?

LangChain হলো একটি **Framework** যা AI Application-এর বিভিন্ন Component-কে একসাথে যুক্ত করে।

এটি—

* AI Model
* Prompt
* Memory
* Tools
* Agent
* Database
* Vector Store

সবকিছু Connect করে।

---

# 🚫 LangChain কী নয়?

LangChain নিজে কোনো AI Model নয়।

এটি নিচের কোনোটিই নয়—

* GPT
* Claude
* Gemini
* DeepSeek
* Llama

এগুলো AI Model।

LangChain শুধুমাত্র এগুলোকে ব্যবহার করার Framework।

```text
            LangChain
                │
   ┌────────────┼────────────┐
   │            │            │
   ▼            ▼            ▼
 OpenAI      Gemini      Claude
```

---

# 🍕 Real Life Example

ধরুন একটি Restaurant আছে।

Restaurant-এ—

* Chef
* Waiter
* Cashier
* Delivery Boy

আছে।

কিন্তু পুরো Restaurant কে Manage করে?

**Restaurant Management System**

ঠিক তেমনি—

```text
GPT
Claude
Gemini
Llama

↓

LangChain
```

LangChain সবগুলো Component-কে Manage করে।

---

# ⚙️ LangChain Architecture

```text
              User
                │
                ▼
          LangChain
      ┌──────┼─────────┐
      ▼      ▼         ▼
 Prompt Memory      Tools
      ▼      ▼         ▼
 Retriever VectorDB APIs
          \      |      /
           ▼     ▼     ▼
               LLM
                │
                ▼
             Response
```

---

# 🏗️ Core Components

LangChain-এর গুরুত্বপূর্ণ Component গুলো হলো—

* Models
* Prompt Templates
* Chains
* Memory
* Document Loaders
* Text Splitters
* Embeddings
* Vector Stores
* Retrievers
* Tools
* Agents
* Output Parsers

---

# 1️⃣ Models

Model হলো AI Brain।

Examples

* GPT
* Gemini
* Claude
* Llama

### Example

```ts
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "gpt-4.1",
});
```

---

# 2️⃣ Prompt Templates

Prompt হলো AI-কে দেওয়া Instruction।

```ts
import { ChatPromptTemplate } from "@langchain/core/prompts";

const prompt = ChatPromptTemplate.fromTemplate(`
You are a helpful assistant.

Question:
{question}
`);
```

---

# 3️⃣ Chains

Chain মানে Multiple Step একসাথে Execute করা।

```text
Prompt
   │
   ▼
Model
   │
   ▼
Output
```

### Example

```ts
const chain = prompt.pipe(model);

const response = await chain.invoke({
  question: "What is LangChain?",
});

console.log(response.content);
```

---

# 4️⃣ Memory

Memory AI-কে Previous Conversation মনে রাখতে সাহায্য করে।

```text
User:
Hi

↓

AI:
Hello

↓

User:
What's my name?
```

Memory থাকলে AI Conversation-এর Context বুঝতে পারে।

---

# 5️⃣ Document Loader

PDF, CSV, Word, TXT, Website ইত্যাদি Load করার জন্য ব্যবহৃত হয়।

```ts
import { PDFLoader } from "@langchain/community/document_loaders/fs/pdf";

const loader = new PDFLoader("./book.pdf");

const docs = await loader.load();
```

---

# 6️⃣ Text Splitter

LLM একসাথে অনেক বড় Text Process করতে পারে না।

তাই Text ছোট ছোট Chunk-এ ভাগ করা হয়।

```text
Book

↓

Chunk 1

↓

Chunk 2

↓

Chunk 3
```

```ts
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,
  chunkOverlap: 200,
});

const chunks = await splitter.splitDocuments(docs);
```

---

# 7️⃣ Embeddings

Embedding হলো Text-এর Numerical Representation।

```text
"I love AI"

↓

[0.45, 0.18, 0.91, ...]
```

এই Vector Similarity Search-এর জন্য ব্যবহার হয়।

---

# 8️⃣ Vector Store

Embedding Store করার Database।

জনপ্রিয় Vector Database

* Pinecone
* Chroma
* Weaviate
* Qdrant
* Milvus
* PGVector

---

# 9️⃣ Retriever

Retriever Vector Database থেকে Relevant Information খুঁজে বের করে।

```text
User Question

↓

Retriever

↓

Relevant Documents

↓

LLM

↓

Answer
```

---

# 🔟 Tools

AI-কে External Service ব্যবহার করতে দেয়।

যেমন—

* Calculator
* Weather API
* Google Search
* SQL Database
* Email
* GitHub API

---

# 1️⃣1️⃣ Agents

Agent নিজে সিদ্ধান্ত নিতে পারে কোন Tool ব্যবহার করবে।

```text
Need Calculator?

↓

Use Calculator

Need Search?

↓

Search

Need Database?

↓

Run SQL
```

---

# 1️⃣2️⃣ Output Parsers

LLM-এর Response নির্দিষ্ট Format-এ Convert করে।

Examples

* JSON
* Markdown
* CSV
* XML

---

# 💻 Simple LangChain Example

```ts
import { ChatOpenAI } from "@langchain/openai";
import { ChatPromptTemplate } from "@langchain/core/prompts";

const model = new ChatOpenAI({
  model: "gpt-4.1",
});

const prompt = ChatPromptTemplate.fromTemplate(`
Explain this:

{topic}
`);

const chain = prompt.pipe(model);

const response = await chain.invoke({
  topic: "LangChain",
});

console.log(response.content);
```

---

# 🔄 Workflow

```text
User Input

↓

Prompt

↓

LLM

↓

Response
```

---

# 📚 Real World RAG Workflow

```text
User Question

↓

Retriever

↓

Vector Database

↓

Relevant Chunks

↓

Prompt

↓

LLM

↓

Answer
```

---

# 🌍 কোথায় LangChain ব্যবহার হয়?

* AI Chatbot
* AI Agent
* Document Q&A
* PDF Chat
* Customer Support
* SQL Chat
* Research Assistant
* AI Automation
* Email Assistant
* Code Assistant
* RAG Application
* Multi-Agent Systems

---

# ✅ Advantages

* Less Boilerplate Code
* Multiple AI Model Support
* Modular Architecture
* Easy RAG Development
* Hundreds of Integrations
* Production Ready
* Scalable

---

# ⚠️ Limitations

* Beginner-এর জন্য Learning Curve আছে।
* Version Update-এর কারণে Breaking Changes হতে পারে।
* ছোট Project-এর জন্য Overkill হতে পারে।
* Debugging কিছুটা কঠিন হতে পারে।

---

# ✅ কখন LangChain ব্যবহার করবেন?

* AI Chatbot
* AI Agent
* RAG
* PDF Chat
* Document Search
* Tool Calling
* Multi-step Workflow
* Database Q&A

---

# ❌ কখন LangChain ব্যবহার না করলেও চলবে?

যদি শুধু একটি Prompt পাঠিয়ে Response নিতে চান, তাহলে OpenAI SDK ব্যবহার করাই যথেষ্ট।

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

const response = await client.responses.create({
  model: "gpt-4.1",
  input: "What is LangChain?",
});

console.log(response.output_text);
```

---

# 🗺️ LangChain Ecosystem

```text
                    LangChain
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
     Models         Prompts          Chains
        │               │                │
        ├───────────────┼────────────────┤
        ▼               ▼                ▼
   Memory        Document Loaders   Text Splitters
        │               │                │
        ├───────────────┼────────────────┤
        ▼               ▼                ▼
 Embeddings      Vector Stores     Retrievers
                        │
                        ▼
                      Tools
                        │
                        ▼
                     Agents
                        │
                        ▼
                 Final AI Response
```

---

# 📌 Summary

LangChain হলো একটি Powerful AI Framework যা Large Language Models-এর উপর Production-ready AI Application তৈরি করা সহজ করে।

এটি Prompt, Models, Chains, Memory, Document Loader, Embeddings, Vector Database, Retriever, Tools এবং Agents-কে একসাথে ব্যবহার করে Complex AI Workflow তৈরি করতে সাহায্য করে।

ছোট Prompt-Response Application-এর জন্য LangChain প্রয়োজন নাও হতে পারে, কিন্তু **RAG, AI Agents, Document Q&A, AI Automation এবং Enterprise AI Applications** তৈরির জন্য এটি অন্যতম সেরা Framework।

---

# 📚 Next Topic

➡️ **02 - LangChain Installation & Project Setup (JavaScript/TypeScript)**

এখানে আমরা শিখবো—

* Node.js Project Setup
* TypeScript Configuration
* LangChain Installation
* OpenAI Setup
* Environment Variables
* First LangChain Program
* Project Folder Structure

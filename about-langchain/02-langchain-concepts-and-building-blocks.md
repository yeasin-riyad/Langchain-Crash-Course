# 🧱 LangChain Concepts & Building Blocks (JavaScript/TypeScript)

> A complete beginner-friendly guide to understanding the core concepts and building blocks of LangChain using JavaScript/TypeScript.

---

# 📚 Table of Contents

* What are LangChain Concepts?
* What are Building Blocks?
* LangChain Architecture
* Models
* Prompts
* Messages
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
* Complete Data Flow
* Real World Workflow
* Component Relationships
* Best Practices
* Summary
* Next Topic

---

# 🤔 What are LangChain Concepts?

LangChain শুধুমাত্র একটি Library নয়।

এটি একটি **Modular Framework**, যেখানে প্রতিটি Component-এর নির্দিষ্ট একটি দায়িত্ব (Responsibility) রয়েছে।

React-এ যেমন—

* Components
* Hooks
* Props
* State

বুঝতে হয়,

ঠিক তেমনি LangChain-এ বুঝতে হয়—

* Models
* Prompts
* Chains
* Memory
* Tools
* Agents
* Retriever
* Embeddings
* Vector Store

---

# 🧱 What are Building Blocks?

Building Block বলতে এমন Component-কে বোঝায় যেগুলো একসাথে মিলে একটি সম্পূর্ণ AI Application তৈরি করে।

ধরুন User একটি প্রশ্ন করলো—

> **"আমার PDF থেকে JavaScript সম্পর্কে Summary তৈরি করো।"**

AI-কে এই উত্তর দেওয়ার জন্য অনেকগুলো Step Follow করতে হবে।

```text
User Question
      │
      ▼
Document Loader
      │
      ▼
Text Splitter
      │
      ▼
Embeddings
      │
      ▼
Vector Store
      │
      ▼
Retriever
      │
      ▼
Prompt
      │
      ▼
LLM
      │
      ▼
Output Parser
      │
      ▼
Final Response
```

---

# 🏗️ LangChain Architecture

```text
                    User
                      │
                      ▼
                 LangChain
        ┌─────────┼─────────┐
        ▼         ▼         ▼
    Prompt     Memory     Tools
        ▼         ▼         ▼
 Retriever    VectorDB    APIs
        \         │        /
         ▼        ▼       ▼
               Chat Model
                   │
                   ▼
             Output Parser
                   │
                   ▼
            Final Response
```

---

# 🧠 LangChain Core Building Blocks

```text
                LangChain
                    │
    ┌───────────────┼────────────────┐
    ▼               ▼                ▼
 Models          Prompts         Messages
    ▼               ▼                ▼
 Chains         Memory      Document Loader
    ▼               ▼                ▼
 Text Splitter Embeddings   Vector Store
    ▼               ▼                ▼
 Retriever      Tools      Output Parser
                    │
                    ▼
                  Agents
```

---

# 1️⃣ Models

Model হলো AI-এর Brain।

এটি User-এর Input বুঝে Response তৈরি করে।

জনপ্রিয় Model

* GPT
* Claude
* Gemini
* Llama
* DeepSeek
* Mistral

---

## JavaScript Example

```ts
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "gpt-4.1",
  temperature: 0.7,
});
```

---

## Model Flow

```text
User Question

↓

Model

↓

AI Response
```

---

# 2️⃣ Prompts

Prompt হলো AI-এর জন্য Instruction।

উদাহরণ—

```text
You are a JavaScript Teacher.

Always answer in Bangla.
```

---

## Dynamic Prompt Example

```ts
import { ChatPromptTemplate } from "@langchain/core/prompts";

const prompt = ChatPromptTemplate.fromTemplate(`
You are an expert JavaScript teacher.

Question:

{question}
`);
```

---

## Prompt Flow

```text
Prompt Template

↓

Variables Replace

↓

Final Prompt

↓

Model
```

---

# 3️⃣ Messages

Chat Model সাধারণ String নিয়ে কাজ করে না।

এটি Message Object ব্যবহার করে।

Message-এর প্রধান ধরন—

* System Message
* Human Message
* AI Message
* Tool Message

---

## Example

```ts
import {
  SystemMessage,
  HumanMessage,
} from "@langchain/core/messages";

const messages = [
  new SystemMessage(
    "You are a JavaScript teacher."
  ),

  new HumanMessage(
    "Explain Closure."
  ),
];
```

---

## Message Flow

```text
System Message

↓

Human Message

↓

AI Message

↓

Human Message

↓

AI Message
```

---

# 4️⃣ Chains

Chain হলো Multiple Step Workflow।

Simple Chain

```text
Prompt

↓

Model

↓

Response
```

---

Complex Chain

```text
Prompt

↓

Retriever

↓

Model

↓

Parser

↓

Response
```

---

## Example

```ts
const chain = prompt.pipe(model);

const response = await chain.invoke({
  question: "Explain Promise",
});

console.log(response.content);
```

---

# কেন Chain ব্যবহার করবো?

কারণ বাস্তব Application-এ অনেক Step একসাথে Execute করতে হয়।

উদাহরণ

```text
Input

↓

Translate

↓

Summarize

↓

Explain

↓

Output
```

---

# 5️⃣ Memory

Memory Conversation-এর Context মনে রাখে।

Without Memory

```text
User:
My name is Yeasin.

↓

User:
What's my name?

↓

AI:
I don't know.
```

---

With Memory

```text
User:
My name is Yeasin.

↓

User:
What's my name?

↓

AI:
Your name is Yeasin.
```

---

Memory ব্যবহৃত হয়—

* AI Chatbot
* Customer Support
* AI Assistant
* Personal AI

---

# 6️⃣ Document Loader

Document Loader বিভিন্ন Source থেকে Data Load করে।

Supported Sources

* PDF
* Word
* CSV
* TXT
* JSON
* HTML
* Markdown
* Websites
* Database

---

## Example

```ts
import { PDFLoader } from "@langchain/community/document_loaders/fs/pdf";

const loader = new PDFLoader("./book.pdf");

const docs = await loader.load();
```

---

## Workflow

```text
PDF

↓

Document Loader

↓

Documents
```

---

# 7️⃣ Text Splitter

LLM-এর Context Window সীমিত।

তাই বড় Document-কে ছোট ছোট Chunk-এ ভাগ করা হয়।

```text
Book

↓

Chunk 1

↓

Chunk 2

↓

Chunk 3
```

---

## Example

```ts
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,
  chunkOverlap: 200,
});

const chunks = await splitter.splitDocuments(docs);
```

---

## Chunk Overlap কেন দরকার?

Chunk 1

```text
JavaScript was created
```

Chunk 2

```text
created by Brendan Eich
```

Overlap থাকার কারণে Context হারিয়ে যায় না।

---

# 8️⃣ Embeddings

Embedding Text-কে Numerical Vector-এ রূপান্তর করে।

```text
"I love AI"

↓

[0.45, 0.11, 0.93, ...]
```

Computer Meaning বোঝে না।

Computer Number বোঝে।

Embedding সেই কাজ করে।

---

# 9️⃣ Vector Store

Vector Store Embedding সংরক্ষণ করে।

জনপ্রিয় Vector Database

* Pinecone
* Chroma
* Weaviate
* Qdrant
* PGVector
* Milvus

---

## Workflow

```text
Text

↓

Embedding

↓

Vector Database
```

---

# 🔟 Retriever

Retriever Vector Database থেকে সবচেয়ে Relevant Information খুঁজে বের করে।

```text
Question

↓

Embedding

↓

Similarity Search

↓

Relevant Chunks
```

Retriever হলো RAG Application-এর সবচেয়ে গুরুত্বপূর্ণ Component।

---

# 1️⃣1️⃣ Tools

Tool AI-কে External Service ব্যবহার করতে দেয়।

Examples

* Calculator
* Google Search
* Weather API
* SQL Database
* GitHub API
* Gmail API
* Slack

---

## Workflow

```text
User

↓

Agent

↓

Tool

↓

External API

↓

Result

↓

LLM
```

---

# 1️⃣2️⃣ Agents

Agent হলো Decision Maker।

এটি নিজে সিদ্ধান্ত নেয়—

* কোন Tool ব্যবহার করবে
* কখন Search করবে
* কখন Database Query করবে

```text
Need Search?

↓

Search Tool

Need Calculator?

↓

Calculator

Need SQL?

↓

Database Tool
```

---

# 1️⃣3️⃣ Output Parsers

Output Parser LLM-এর Response-কে নির্দিষ্ট Format-এ Convert করে।

উদাহরণ

LLM Output

```text
Name: Yeasin

Age: 24
```

↓

JSON

```json
{
  "name": "Yeasin",
  "age": 24
}
```

---

# 🔄 Complete LangChain Data Flow

```text
                    User
                      │
                      ▼
                  Prompt
                      │
                      ▼
                Chat Model
      ┌───────────────┼────────────────┐
      ▼               ▼                ▼
 Retriever         Memory          Tools
      │               │                │
      ▼               ▼                ▼
 Vector Store     History        External APIs
      │
      ▼
 Relevant Context
      │
      ▼
 Chat Model
      │
      ▼
 Output Parser
      │
      ▼
 Final Response
```

---

# 🌍 Real World RAG Workflow

```text
User

↓

Ask Question

↓

Document Loader

↓

Text Splitter

↓

Embeddings

↓

Vector Store

↓

Retriever

↓

Relevant Context

↓

Prompt

↓

LLM

↓

Answer
```

---

# 🔗 Component Relationship

| Component       | Responsibility                       |
| --------------- | ------------------------------------ |
| Model           | AI Response Generate করে             |
| Prompt          | AI-কে Instruction দেয়               |
| Messages        | Conversation Structure তৈরি করে      |
| Chain           | একাধিক Step Connect করে              |
| Memory          | Previous Context মনে রাখে            |
| Document Loader | File/Data Load করে                   |
| Text Splitter   | Document Chunk করে                   |
| Embeddings      | Text → Vector রূপান্তর করে           |
| Vector Store    | Vector সংরক্ষণ করে                   |
| Retriever       | Relevant Context খুঁজে আনে           |
| Tools           | External Service ব্যবহার করে         |
| Agents          | কোন Tool ব্যবহার করবে সিদ্ধান্ত নেয় |
| Output Parser   | Structured Output তৈরি করে           |

---

# 💡 Best Practices

## ✅ Prompt এবং Model আলাদা রাখুন

Prompt পরিবর্তন করা সহজ হবে।

---

## ✅ বড় Document Chunk করুন

একসাথে পুরো Document Model-এ পাঠাবেন না।

---

## ✅ Embedding Cache ব্যবহার করুন

অপ্রয়োজনীয় Embedding তৈরি কমবে।

---

## ✅ Retriever ব্যবহার করুন

শুধু প্রয়োজনীয় Context Model-এ পাঠান।

---

## ✅ Agent শুধুমাত্র প্রয়োজন হলে ব্যবহার করুন

সব Project-এ Agent দরকার হয় না।

---

## ✅ Output Parser ব্যবহার করুন

JSON বা Structured Response পাওয়া সহজ হবে।

---

# 📌 Summary

LangChain একটি **Modular AI Framework**, যেখানে প্রতিটি Building Block-এর নির্দিষ্ট দায়িত্ব রয়েছে।

* **Model** উত্তর তৈরি করে।
* **Prompt** নির্দেশনা দেয়।
* **Messages** Conversation Structure তৈরি করে।
* **Chain** একাধিক Step যুক্ত করে।
* **Memory** Context মনে রাখে।
* **Document Loader** বিভিন্ন Source থেকে Data আনে।
* **Text Splitter** বড় Document-কে ছোট Chunk-এ ভাগ করে।
* **Embeddings** Text-কে Vector-এ রূপান্তর করে।
* **Vector Store** Vector সংরক্ষণ করে।
* **Retriever** প্রাসঙ্গিক তথ্য খুঁজে আনে।
* **Tools** External Service ব্যবহার করে।
* **Agent** সিদ্ধান্ত নেয় কোন Tool ব্যবহার হবে।
* **Output Parser** Response-কে Structured Format-এ রূপান্তর করে।

এই Component-গুলো একসাথে কাজ করেই একটি Production-ready AI Application তৈরি হয়।

---

# 🚀 Next Topic

## **03 - LangChain Installation & Project Setup (JavaScript/TypeScript)**

এই অধ্যায়ে আমরা শিখবো—

* Node.js Project Setup
* TypeScript Configuration
* LangChain Installation
* OpenAI Package Setup
* Environment Variables
* First LangChain Application
* Project Folder Structure
* Best Practices

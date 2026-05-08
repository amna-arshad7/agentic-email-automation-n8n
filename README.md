# 🤖 n8n Agentic Research & Email Automation System
---

## 📌 Overview

An agentic AI workflow built on **n8n Cloud** that automatically researches a topic using **Google Gemini AI**, filters results by confidence, checks for duplicates, makes AI-driven decisions, and delivers structured **email reports** via Gmail.

---

## ⚙️ Tech Stack

| Component | Technology |
|-----------|------------|
| Workflow Platform | n8n Cloud |
| AI / LLM API | Google Gemini 2.0 Flash |
| Email Service | Gmail OAuth2 |
| Memory Storage | n8n Static Workflow Data |
| Language | JavaScript (Node.js) |

---

## 🔁 Workflow Flow

```
When clicking 'Execute workflow'
        ↓
    Edit Fields
        ↓
    HTTP Request  (Gemini Research)
        ↓
Code in JavaScript  (Parse Response)
        ↓
       If  (confidence >= 0.7)
        ↓ true
Code in JavaScript1  (Memory Check)
        ↓
   HTTP Request1  (AI Decision)
        ↓
Code in JavaScript2  (Parse Decision)
        ↓
      Switch  (send / ignore / escalate)
     /       |        \
Send a     Ignore   Escalate
message
     \       |        /
  Code in JavaScript3  (Logging)
```

---

## 🧩 Node Description

| # | Node Name | Purpose |
|---|-----------|---------|
| 1 | When clicking 'Execute workflow' | Manual trigger to start workflow |
| 2 | Edit Fields | Normalize input, generate timestamp & request_id |
| 3 | HTTP Request | Call Gemini API for AI-based research |
| 4 | Code in JavaScript | Parse & transform Gemini response to structured JSON |
| 5 | If | Filter — pass only confidence score >= 0.7 |
| 6 | Code in JavaScript1 | Memory check — detect & skip duplicates |
| 7 | HTTP Request1 | Second Gemini call for AI decision layer |
| 8 | Code in JavaScript2 | Parse AI decision (send/ignore/escalate) |
| 9 | Switch | Branch workflow based on decision value |
| 10 | Send a message | Send structured HTML email via Gmail |
| 11 | Code in JavaScript3 | Log execution details with timestamp |

---

## 🚀 Input Format

```json
{
  "topic": "AI automation trends",
  "audience": "technical lead",
  "priority": "high"
}
```

---

## ✅ Features Implemented

- **🔄 Retry Logic** — Both Gemini API nodes retry up to 3 times with 5s wait
- **🧠 AI Decision Layer** — Gemini decides: `send`, `ignore`, or `escalate`
- **💾 Memory & Deduplication** — Skips already-processed items using Static Data
- **🔀 Branching Logic** — Switch node + IF node for smart routing
- **📧 Structured Email** — HTML email with title, summary, insight, confidence
- **🔐 Credential Management** — Gmail OAuth2, no hardcoded API keys
- **📋 Execution Logging** — Every run logged with timestamp and status

---

## 📊 Execution Results

| Run | Status | Description |
|-----|--------|-------------|
| Run 1 | ✅ Success | Research done, email sent (decision: send) |
| Run 2 | ✅ Duplicate | Same topic detected, processing skipped |
| Run 3 | ✅ Filtered | Low confidence result filtered by IF node |

---


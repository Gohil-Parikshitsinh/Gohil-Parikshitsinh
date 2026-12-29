# Parikshitsinh Gohil — AI Engineer (Agentic AI · LLM Agents · Speech AI)

I build AI agents and voice tools that people use at work every day. As an **Agentic AI Intern at Gujarat Police (SCRB)**, I built internal systems used by 1,000+ people daily. B.E. Computer Science, L.J. Institute of Engineering and Technology, Ahmedabad (2027).

Also written as *Gohil Parikshitsinh*.

🔗 [Portfolio](https://gohil-parikshitsinh.github.io/gohilp) · [LinkedIn](https://www.linkedin.com/in/parikshitsinh-gohil) · [Pargo Tech](https://pargotech.vercel.app)

**Open to:** AI engineer, forward-deployed engineer and founder's-office roles. Remote, Bangalore or Pune.

---

## Projects

### [Vaani](https://github.com/Gohil-Parikshitsinh/vaani): offline voice dictation in English, Hindi and Gujarati
**Problem:** Police officers spend hours typing reports and letters, often in Gujarati or Hindi. Cloud dictation tools weren't an option, because sensitive audio can't leave the office machine.
**What I did:** I built Vaani on my own: a hold-to-talk dictation tool that runs fully offline on an ordinary laptop CPU and types clean, punctuated text into any app.
**Outcome:** Gujarat Police officers use it for their daily work. It runs at **1.3 s p50 latency** with no GPU, and int8 quantization plus streaming inference cut the **word error rate by 15%** on a 100-clip multilingual test set.

`faster-whisper` · `Ollama` · `Tauri` · `React` · `Python`

### [Tremor](https://github.com/Gohil-Parikshitsinh/tremor): early warning for rumours and rising tension
**Problem:** Rumours that lead to unrest spread across news and social media in Gujarati, Hindi and Hinglish faster than any team can read them. By the time someone notices, it is often too late to step in.
**What I did:** I designed and built a multi-agent system that collects public content, LangGraph agents check each signal against other sources, and an analyst sees it on a map. Nothing goes out automatically: a person approves or dismisses every alert, because a false alarm here has real consequences.
**Outcome:** Instead of reading thousands of posts, an analyst reviews a short list of checked alerts on a map, each with its sources attached.

`LangGraph` · `LiteLLM` · `FastAPI` · `Celery` · `PostgreSQL` · `React`

### [SupportDesk](https://github.com/Gohil-Parikshitsinh/supportdesk): AI customer support that businesses can trust
**Problem:** Businesses want an AI agent for support, but they can't risk it promising a refund it shouldn't, making up a policy, or showing one customer's data to another.
**What I did:** I built a multi-tenant platform where each business uploads its policies and sets its own rules. The LLM can only *propose* an action, and a deterministic policy validator decides whether it runs. When the agent is unsure, it hands off to a human.
**Outcome:** Every answer cites the exact policy page it comes from. Tenant data is isolated at the database level with Postgres Row-Level Security, so a coding mistake can't leak one business's data to another.

`LangGraph` · `FastAPI` · `PostgreSQL` · `pgvector` · `React`

---

## Freelance work
I've built production software for small businesses: ERP systems for a manufacturer and a hotel, a clothing-brand e-commerce store, a marketing-agency SaaS, an influencer management platform, a payroll app, and a computer-vision model that checks workers' safety gear at a chemical plant.

## Tech stack
**AI / ML:** LangGraph, LangChain, LiteLLM, Ollama, faster-whisper, OpenAI / Gemini / Groq APIs, RAG, PyTorch, OpenCV, YOLO
**Backend:** Python, FastAPI, Flask, Node.js, Express, Celery, PostgreSQL, MongoDB, Redis
**Frontend:** React, Next.js, TypeScript, Tauri
**Tools:** Docker, Git, Linux, Vercel, Render

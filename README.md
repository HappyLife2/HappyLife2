<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/studio-cover-mobile.webp">
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/studio-cover-motion.webp">
  <img src="assets/studio-cover.webp" width="100%" alt="Jehad Altoutou, applied AI engineer in Dubai. A pixel-art workstation looks out over the city at night.">
</picture>

# Jehad Altoutou · Applied AI & automation

I lead the design and delivery of **Prime Radiant**, **Assessify** and the **Certification Academy** at Janus Digital Global. I work with the CEO on what to build and with the people who will run it after launch. My work spans knowledge retrieval, multimodal agents and the operational handoffs that follow a call, an interview or a failed workflow.

[Run the Python lab](https://colab.research.google.com/github/HappyLife2/HappyLife2/blob/main/labs/review-routing.ipynb) · [Public code & demos](#public-projects) · [Production work](#production-work) · [Skills & tools](#skills-and-tools) · [LinkedIn](https://www.linkedin.com/in/jehad-altoutou-897611327/)

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/production-results-mobile.webp">
  <img src="assets/production-results.webp" width="100%" alt="350,000+ voice calls in two months. Prime Radiant setup went from two hours to five minutes. Agent agreement with expert decisions rose from 59% to 81% in a 12-run evaluation.">
</picture>

## Engineering playground

### When should an AI agent hand work to a person?

At Janus, I tested revised Claude Code instructions against expert decisions. In a **12-run benchmark**, agreement rose from **59% to 81%** while input token use fell **25%**.

I made a small, runnable notebook to explore a related decision. Give a service-desk agent eight fictional requests, change its confidence threshold, and watch what reaches a human. At **0.80** it acts on four requests and gets one wrong. At **0.85** it acts on three and gets all three right. Try the *Missing source* case to see why a confident suggestion can still need review.

**[Run the lab in Colab](https://colab.research.google.com/github/HappyLife2/HappyLife2/blob/main/labs/review-routing.ipynb)** · [Read the executed notebook on GitHub](labs/review-routing.ipynb)

The lab uses fixed sample suggestions and runs in standard Python without an API key. Its outputs come from the eight example requests.

## Public projects

### Jarvis for macOS · Voice, vision and desktop tools

Say a wake word, ask about an object in front of the camera, and hear the reply. I built the conversation loop that connects **openWakeWord, Whisper, GPT-4o vision and speech synthesis**. The same loop can dispatch a desktop action and return its result to the conversation.

**Trace one request** · [Wake-word listener](https://github.com/HappyLife2/Mac-AI-Intellegence/blob/main/satellite/audio.py) → [Conversation loop](https://github.com/HappyLife2/Mac-AI-Intellegence/blob/main/satellite/main.py) → [Tool dispatch](https://github.com/HappyLife2/Mac-AI-Intellegence/blob/main/satellite/tools.py)

<details>
<summary><strong>See how a spoken request becomes a tool call</strong></summary>

```mermaid
flowchart LR
    A["Wake word"] --> B["Record speech"]
    B --> C["Whisper transcript"]
    C --> D["Model responds"]
    D --> E["Spoken reply"]
    D --> F["Desktop tool"]
    F --> G["Tool result"]
    G --> E
```

</details>

### OrbitBoard · Work tracking across departments

I built a **Next.js and Prisma** application where teams manage boards, tasks, permissions and threaded updates. The walkthrough opens a task discussion and shows how a team can review the evidence without leaving the board.

<a href="https://github.com/HappyLife2/task-orchestrator"><picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/orbitboard-walkthrough.webp">
  <img src="assets/orbitboard-still.webp" width="100%" alt="OrbitBoard running with a sample AI rollout board. A task opens into a discussion about checking source citations.">
</picture></a>

*Captured from the running public application with a fictional workspace.* [Explore OrbitBoard](https://github.com/HappyLife2/task-orchestrator) · [Read the data model](https://github.com/HappyLife2/task-orchestrator/blob/main/prisma/schema.prisma) · [Inspect the board UI](https://github.com/HappyLife2/task-orchestrator/blob/main/src/components/BoardView.tsx)

### Dubai ROI Calculator · What changes when rent changes?

I separated the **TypeScript** financial model from the **Next.js** interface so the assumptions can be tested independently. In the sample below, changing annual rent from **AED 110,000 to AED 130,000** moves calculated monthly cash flow from **AED 103 to AED 1,607**, with the other inputs held constant.

<a href="https://github.com/HappyLife2/ROI-Calculator"><img src="assets/roi-comparison.webp" width="100%" alt="Two runs of the public calculator, with annual rent of AED 110,000 and AED 130,000. Net yield changes from 5.42% to 6.62%."></a>

[Read the calculation](https://github.com/HappyLife2/ROI-Calculator/blob/main/lib/roiCalculator.ts) · [Inspect the test cases](https://github.com/HappyLife2/ROI-Calculator/blob/main/lib/roiCalculator.test.ts)

<details>
<summary><strong>More experiments in native apps and computer vision</strong></summary>

- **Nomi** is a native macOS companion I designed around the MacBook notch. An AppKit window hosts the SwiftUI interface. A state machine handles listening, thinking, speaking and requesting approval. This one is a private build.
- **Eye-closure detection** uses facial landmarks from dlib and OpenCV to calculate the eye aspect ratio. An alert sounds only after the threshold is crossed for consecutive frames. [Read the Python prototype](https://github.com/HappyLife2/Driver_Drowsiness_Detection/blob/main/Drowsiness_Detection.py)

</details>

## Production work

### Prime Radiant · Company knowledge with a paper trail

When a colleague asks *why did we decide this?*, a summary is only half an answer. I built Prime Radiant so teams can follow a decision back to the documents behind it. The first version made people wait through indexing. Moving that work into background agents cut **hands-on setup from two hours to five minutes**.

### Assessify · From interview evidence to an HR decision

I designed and built a recruiting platform that lets HR compare a résumé claim with what a candidate actually said in the interview. HR chose Assessify over a commercial alternative. I designed the role-based **Model Context Protocol (MCP)** interface that gives Claude access to **100+ tools**, then interviewed and onboarded the engineer who took over development.

### Certification Academy · Giving trainers control of the material

Field engineers needed interactive instruction, and the training lead needed to maintain it. I prototyped the first interactive lesson **in one day** and handed over the authoring workflow so the training lead could build the next lesson independently.

### KAYE & CO. · Voice and WhatsApp at brokerage scale

I connected **Twilio and Retell AI** to the brokerage CRM so a lead arrived with the caller’s intent and next step. The voice agents handled **350,000+ outbound calls in two months**. On WhatsApp, automating routine questions and follow-ups cut repetitive communication **60%** and improved response times **40%**.

<details>
<summary><strong>Follow the workflow from a call to a person</strong></summary>

1. The voice agent conducts the qualification call and records the conversation outcome.
2. The CRM receives the qualified lead, the caller’s intent and the next action for the sales team.
3. WhatsApp assistants handle routine questions and follow-ups. n8n workflows route approvals and flag exceptions.
4. For internal questions, I built retrieval-augmented generation (RAG) workflows with **Pinecone and OpenAI embeddings** so staff could search policies, contracts and deal information.

</details>

### Property Shop Investment · Catching stalled work across teams

I built an operations platform that replaced spreadsheet-based task tracking. A Slack assistant let teams query live CRM data, overdue tasks triggered escalations, and managers received reports built from operational records. I used **Python, TypeScript, n8n, OpenAI and Claude**, with structured outputs, validation, retries and failure alerts before handover.

## Skills and tools

| Area | Tools and decisions |
| --- | --- |
| **Applied AI & evaluation** | OpenAI, Claude, structured outputs, prompt evaluation, confidence checks and human review. I compare agent decisions with expert judgments and track the cost of each change. |
| **Knowledge & retrieval** | RAG, Pinecone, embeddings and background indexing. I design for source attribution and for the time it takes a new team to get started. |
| **Voice & conversation** | Twilio, Retell AI, WhatsApp, Whisper and openWakeWord. I connect conversation outcomes to CRM records and the person responsible for follow-up. |
| **Automation & integrations** | n8n, Python, TypeScript, REST APIs, webhooks, Slack and Google Workspace. I design retries, validation and escalation around the way each workflow can fail. |
| **Full-stack & infrastructure** | Next.js, React, Prisma, PostgreSQL, SQLite, Docker and Caddy. I build the interface, data model and services behind the workflow. |
| **Native development & vision** | Swift, AppKit and SwiftUI for macOS interfaces. Python, OpenCV and dlib for camera input and landmark-based prototypes. |
| **Technical leadership** | Architecture decisions, product prioritisation with leadership, technical hiring, mentoring, rollout and handover to the team that owns the result. |

**Based in Dubai, UAE.** [Connect on LinkedIn](https://www.linkedin.com/in/jehad-altoutou-897611327/)

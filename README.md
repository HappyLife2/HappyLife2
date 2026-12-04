<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/studio-cover-mobile.webp">
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/studio-cover-motion.webp">
  <img src="assets/studio-cover.webp" width="100%" alt="Jehad Altoutou, applied AI engineer in Dubai. A pixel-art workstation looks out over the city at night.">
</picture>

# Jehad Altoutou · Applied AI & automation

I lead AI product design and architecture at **Janus Digital Global**, where I work with the CEO on what to build. I rebuilt how teams get started with **Prime Radiant**, built **Assessify** with HR, and onboarded the engineer who took over its development. My work also includes the **Certification Academy**, voice agents for KAYE & CO., and a personal SaaS product, **Dubai Property Leads**.

[Production case studies](#production-work) · [Run the Python lab](https://colab.research.google.com/github/HappyLife2/HappyLife2/blob/main/labs/review-routing.ipynb) · [Public code & demos](#public-projects) · [Skills & tools](#skills-and-tools) · [LinkedIn](https://www.linkedin.com/in/jehad-altoutou-897611327/)

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/production-evidence-mobile.webp">
  <img src="assets/production-evidence.webp" width="100%" alt="350,000+ voice calls in two months. Prime Radiant setup went from two hours to five minutes. More than 100 tools in Assessify’s role-based MCP interface.">
</picture>

## Engineering playground

### When should an AI agent hand work to a person?

I built a layered rulebook for Prime Radiant’s agents. A colleague evaluated revisions against earlier decisions. Claude Code’s agreement with the expert rose from **59% to 81%**, with **25% fewer input tokens**. Those are **in-sample** results from three cases used to tune the rules.

I made a small, runnable notebook to explore a related decision. Give a service-desk agent eight fictional requests, change its confidence threshold, and watch what reaches a human. At **0.80** it acts on four requests and gets one wrong. At **0.85** it acts on three and gets all three right. Try the *Missing source* case to see why a confident suggestion can still need review.

**[Run the lab in Colab](https://colab.research.google.com/github/HappyLife2/HappyLife2/blob/main/labs/review-routing.ipynb)** · [Read the executed notebook on GitHub](labs/review-routing.ipynb)

The lab uses fixed sample suggestions and runs in standard Python without an API key. Its outputs come from the eight example requests.

## Production work

### Prime Radiant · Company knowledge with a paper trail

When a colleague asks *why did we decide this?*, a summary is only half an answer. I built Prime Radiant so teams can follow a decision back to the documents behind it. The first version made people wait through indexing. Moving that work into background agents cut **hands-on setup from two hours to five minutes**.

### Assessify · From interview evidence to an HR decision

I designed and built a recruiting platform that lets HR compare a résumé claim with what a candidate actually said in the interview. HR chose Assessify over a commercial alternative. I designed the role-based **Model Context Protocol (MCP)** interface that gives Claude access to **100+ tools**, then interviewed and onboarded the engineer who took over development.

### Certification Academy · Giving trainers control of the material

Field engineers needed interactive instruction, and the training lead needed to maintain it. I prototyped the first interactive lesson **in one day** and handed over the authoring workflow so the training lead could build the next lesson independently.

### Dubai Property Leads · Personal SaaS for real estate brokerages

I independently designed, built and deployed **Dubai Property Leads**, a personal SaaS product that brokerages use to purchase and manage buyer leads. I own the product end to end, including checkout, fulfillment and customer follow-up.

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

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/HappyLife2/HappyLife2/main/assets/orbitboard-walkthrough.webp">
  <img src="assets/orbitboard-still.webp" width="100%" alt="OrbitBoard running with a sample AI rollout board. A task opens into a discussion about checking source citations.">
</picture>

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

## Skills and tools

- **Applied AI and evaluation.** OpenAI, Claude, tool calling, structured outputs and human review. [Explore the review-routing lab](labs/review-routing.ipynb).
- **Knowledge systems.** Source attribution, background indexing, embeddings and retrieval-augmented generation with Pinecone.
- **Voice and conversation.** Twilio, Retell AI, WhatsApp, Whisper and openWakeWord. [Follow a spoken request through Jarvis](https://github.com/HappyLife2/Mac-AI-Intellegence/blob/main/satellite/main.py).
- **Operations automation.** Python, TypeScript, n8n, REST APIs, webhooks, Slack and Google Workspace. I design retries, validation and escalation for failed workflows.
- **Product engineering.** Next.js, React, Prisma, PostgreSQL, SQLite, Docker and Caddy. [Inspect OrbitBoard’s data model](https://github.com/HappyLife2/task-orchestrator/blob/main/prisma/schema.prisma).
- **Native apps and vision.** Swift, AppKit, SwiftUI, OpenCV and dlib for macOS applications and camera-based prototypes.
- **Technical leadership.** Product prioritisation with executives, architecture decisions, technical hiring, mentoring and handover to product owners.

**Based in Dubai, UAE.** [Connect on LinkedIn](https://www.linkedin.com/in/jehad-altoutou-897611327/)

<!-- Public profile facts, mirrored from the visible sections above.
{
  "name": "Jehad Altoutou",
  "location": "Dubai, United Arab Emirates",
  "disciplines": [
    "Applied AI engineering",
    "Solutions architecture",
    "Operations automation",
    "Technical leadership"
  ],
  "selected_work": {
    "Prime Radiant": "Company knowledge platform. Rebuilt enrollment with background indexing, reducing hands-on setup from two hours to five minutes.",
    "Assessify": "Built an HR recruiting platform for comparing interview evidence with résumé claims. Role-based MCP access exposes more than 100 tools. Onboarded the engineer who took over development.",
    "Certification Academy": "Prototyped an interactive field-engineer lesson and handed course authoring to the training lead.",
    "KAYE & CO.": "Built voice agents that handled 350,000+ outbound calls in two months and connected lead outcomes to the CRM.",
    "Property Shop Investment": "Built live operational reporting, task escalation and Slack-to-CRM workflows.",
    "Dubai Property Leads": "Independently designed, built and deployed a personal SaaS for brokerages, including checkout, fulfillment, lead management and follow-up."
  },
  "technologies": [
    "Python",
    "TypeScript",
    "OpenAI",
    "Claude",
    "n8n",
    "Pinecone",
    "Twilio",
    "Retell AI",
    "Next.js",
    "PostgreSQL",
    "Docker"
  ],
  "public_examples": [
    "Jarvis for macOS",
    "OrbitBoard",
    "Dubai ROI Calculator",
    "Python review-routing notebook"
  ]
}
-->

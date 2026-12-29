![Jay Karki: AI Engineer building agentic AI, hybrid RAG and AI security. Building Regulars.](./assets/header.svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-jaykarki.vercel.app-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://jaykarki.vercel.app) &nbsp; [![LinkedIn](https://img.shields.io/badge/LinkedIn-Jay_Karki-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jay-karki-67259116b/) &nbsp; [![Email](https://img.shields.io/badge/Email-jaykarki004%40gmail.com-7C3AED?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jaykarki004@gmail.com) &nbsp; [![GitHub followers](https://img.shields.io/github/followers/Jay0400?logo=github&style=for-the-badge&color=0E7490)](https://github.com/Jay0400) &nbsp; ![Profile views](https://komarev.com/ghpvc/?username=Jay0400&style=for-the-badge&color=9333EA&label=PROFILE+VIEWS)

# 👋 &nbsp;Hi there

I'm Jay, from Nainital and now based in Hyderabad. I'm a Software Engineer (AI/LLM) with **3 years of software engineering experience**, including **1.5+ years** shipping production Generative AI, multi-agent systems, forward-deployed ERP and data pipelines, and AI Security & Governance.

I like the unglamorous half of AI: turning an LLM prototype into a system that is evaluated, secured, audited and still fast. Outside work I'm building **Regulars**, a restaurant app for India that trusts where people spend, not what they rate. Off the keyboard you'll find me playing football, in a Valorant lobby or singing with a guitar.

&nbsp;

## 🍽️ &nbsp;Side project: Regulars

![Regulars: UPI screenshot, LLM parser, venue match, taste graph, your picks](./assets/regulars.svg)

Star ratings are noisy. Regulars builds a **repeat-spend taste graph**: where people with your taste actually spend money and keep going back.

- **Multimodal LLM parsing:** reads `{merchant, amount, date}` from UPI screenshots and statements, dropping non-food lines on-device (DPDP-ready privacy by design).
- **Entity resolution:** fuzzy-matches messy UPI strings like `PAYTMQR28100...` to real venues with the Google Places API and a human confirmation loop.
- **Ranking:** a `PostgreSQL + pgvector` similarity engine with an explainable *"why this"* pick and an anti-filter-bubble *"stretch pick"* slot.

&nbsp;

## 🚀 &nbsp;What I'm building

| Project | What it does | Status |
| --- | --- | --- |
| 🍽️&nbsp;**Regulars** | Spend-verified restaurant discovery for India: an LLM UPI parser, Google Places entity resolution and a PostgreSQL + pgvector taste graph. | 🔒 In development |
| 🧠&nbsp;[**enterprise&#8209;ai&#8209;brain**](https://github.com/Jay0400/enterprise-ai-brain) | Multi-tenant RBAC hybrid RAG (BM25 + vector, RRF) with a Microsoft Presidio PII gateway and immutable audit logs. | 🚧 In progress |
| 🛡️&nbsp;[**tr&#8209;guardrails**](https://github.com/Jay0400/tr-guardrails) | AI security gateway for agents working on a trade repository: every tool call checked against policy, human approvals and a hash-chained audit trail, with model calls routed through Bifrost. | 🚧 In progress |
| 🛰️&nbsp;[**f4&#8209;sentinel**](https://github.com/Jay0400/f4-sentinel) | LLM evaluation and OWASP LLM Top 10 red-teaming harness with CI regression gates and NIST AI RMF evidence packs. | 🌱 Early stage |
| ⚖️&nbsp;[**claimsense&#8209;crewai**](https://github.com/Jay0400/claimsense-crewai) | Four-agent CrewAI claims adjudication with typed Pydantic schemas, audit logs and confidence-gated human review. | 🌱 Early stage |
| 🕸️&nbsp;[**SKGG**](https://github.com/Jay0400/SKGG) | Turns IT service tickets into a semantic knowledge graph with a FastAPI + React diagnostic assistant. | ✅ Working prototype |
| 🎧&nbsp;[**spotify&#8209;daily&#8209;finds**](https://github.com/Jay0400/spotify-daily-finds) | A daily Spotify playlist of fresh, under-the-radar songs ranked by an LLM, plus nightly genre sorting. Runs free on GitHub Actions. | ✅ Working · v0.2.0 |

&nbsp;

## 💼 &nbsp;Selected production work

- **EU PPWR Compliance Platform:** solo-architected and forward-deployed a 10-module platform for EU Regulation 2025/40, with a sub-2s 6-pillar rules engine, Claude Sonnet schema mapping for SAP S/4HANA (IDoc) and Oracle NetSuite (REST) across thousands of SKUs, and automated DocuSign Annex VII/VIII dossiers.
- **Enterprise AI Gateway Security & Governance:** input/output PII guardrails (Microsoft Presidio + custom regex), prompt-injection defences, container and Helm supply-chain audits (Trivy, Syft, cosign) and v1 STRIDE threat models.
- **Multi-Agent Lease Document Extraction:** a supervisor/sub-agent pipeline with **90%+ accuracy across 100+ document types**, passing an **85% UK lease benchmark**, with selective-page Vision LLM fallback.
- **Semantic Search & Knowledge Engine:** HDBSCAN IT-ticket clustering (**97.6% cluster coverage**) refreshing ChromaDB every 15 minutes, and FAISS semantic search ingestion scaled **5x** over 2+ years of Salesforce cases.

&nbsp;

## 🧰 &nbsp;My toolbox

[![My toolbox](https://skillicons.dev/icons?i=python,cpp,ts,fastapi,postgres,redis,docker,kubernetes,githubactions,linux,git,react&perline=12)](https://skillicons.dev)

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF4F00?style=for-the-badge&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111827?style=for-the-badge&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Microsoft Presidio](https://img.shields.io/badge/Microsoft_Presidio-0078D4?style=for-the-badge&logoColor=white)
![OWASP LLM Top 10](https://img.shields.io/badge/OWASP_LLM_Top_10-000000?style=for-the-badge&logo=owasp&logoColor=white)

&nbsp;

## 🎮 &nbsp;Off the keyboard

![Off the keyboard: football, Valorant, singing and guitar](./assets/hobbies.svg)

&nbsp;

## 📊 &nbsp;Stats

![GitHub Streak](https://streak-stats.demolab.com/?user=Jay0400&theme=dark&background=0a0d18&border=27272a&ring=a78bfa&fire=22d3ee&currStreakLabel=a78bfa&sideLabels=a1a1aa&dates=71717a&currStreakNum=f4f4f5&sideNums=f4f4f5&stroke=27272a)

From Nainital · based in Hyderabad, India · [Portfolio](https://jaykarki.vercel.app) · [LinkedIn](https://www.linkedin.com/in/jay-karki-67259116b/)

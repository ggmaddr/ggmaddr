<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Press+Start+2P&size=22&duration=2600&pause=1200&color=FF3CAC&center=true&vCenter=true&repeat=false&width=720&height=60&lines=%3E+GRADY+TA_" alt="GRADY TA" />

<img src="https://readme-typing-svg.herokuapp.com?font=VT323&size=28&duration=2800&pause=1200&color=2DE2E6&center=true&vCenter=true&width=820&height=50&lines=ai+engineering+%7C+distributed+system;Certified+AWS+Developer+%7C+Certified+Claude+Solution+Architect" alt="ai engineering | distributed system — Certified AWS Developer | Certified Claude Solution Architect" />

<a href="https://gradyta.netlify.app" target="_blank">
  <img src="./assset/porfolio.png" alt="Portfolio preview — cyber retro pixel theme" width="640" />
</a>

[![PORTFOLIO](https://img.shields.io/badge/%3E_PORTFOLIO-gradyta.netlify.app-2DE2E6?style=for-the-badge&labelColor=0F1226)](https://gradyta.netlify.app)
[![LINKEDIN](https://img.shields.io/badge/%3E_LINKEDIN-gradyta-FF3CAC?style=for-the-badge&labelColor=0F1226)](https://linkedin.com/in/gradyta)

[![Claude Certified Architect](https://img.shields.io/badge/★_CERTIFIED-Claude_Certified_Architect-FFD319?style=for-the-badge&labelColor=0F1226)](https://www.credly.com/badges/0f20f909-1261-41d9-8f72-19d166a7cffd)
[![Claude with Google Cloud Vertex AI](https://img.shields.io/badge/★_CERTIFIED-Claude_with_Vertex_AI-FFD319?style=for-the-badge&labelColor=0F1226)](https://verify.skilljar.com/c/ki5ysg7rpwq2)
[![AWS Certified Developer Associate](https://img.shields.io/badge/★_CERTIFIED-AWS_Developer_Associate-FFD319?style=for-the-badge&labelColor=0F1226)](https://www.credly.com/badges/e10e0709-a7df-4f76-8649-9c6f5a7a307e/linked_in_profile)

</div>

```console
grady@github:~$ cat about.txt
  role      Software Engineer @ Centric Software (Dassault Systèmes)
  focus     AI engineering | distributed system
  certs     Claude Certified Architect · Claude with Google Cloud Vertex AI
            AWS Certified Developer Associate
  edu       B.S. Computer Science, San Jose State University — 4.0 GPA, Summa Cum Laude
  motto     Stay curious, furious, to be meritorious.
```

---

## `> cat certs.txt`

| | Certification | Issuer | Skills |
|---|---|---|---|
| 🏆 | **[Claude Certified Architect](https://www.credly.com/badges/0f20f909-1261-41d9-8f72-19d166a7cffd)** | Anthropic · 2026–2027 | AI Solution Architecture · Production AI Systems · Prompt & Context Engineering |
| 🏆 | **[Claude with Google Cloud Vertex AI](https://verify.skilljar.com/c/ki5ysg7rpwq2)** | Anthropic · 2026 | Multi-index RAG · Vector Embeddings · Contextual Retrieval · Reranking |
| ☁️ | **[AWS Certified Developer – Associate](https://www.credly.com/badges/e10e0709-a7df-4f76-8649-9c6f5a7a307e/linked_in_profile)** | Amazon Web Services · 2026–2028 | Cloud Architecture · Distributed Systems · Serverless · High Availability |

---

## `> ls ./projects --featured`

### ▸ [AdLoop — AI Video Ads Optimizer](https://github.com/ggmaddr/AI-Video-Ads-Optimizer) &nbsp;`Dec 2026` &nbsp;[`Demo Page`](https://adloop-grady.pages.dev/) · [`Demo Video`](https://www.linkedin.com/feed/update/urn:li:activity:7536994296470847488/)

<img src="./assset/adloop-node-graph.png" alt="AdLoop node graph — live view of every step in an ad job" width="560" />

![Python](https://img.shields.io/badge/Python-0F1226?style=flat-square&logo=python&logoColor=2DE2E6)
![FastAPI](https://img.shields.io/badge/FastAPI-0F1226?style=flat-square&logo=fastapi&logoColor=2DE2E6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F1226?style=flat-square&logo=postgresql&logoColor=2DE2E6)
![MCP](https://img.shields.io/badge/MCP-0F1226?style=flat-square&logo=anthropic&logoColor=2DE2E6)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-0F1226?style=flat-square&logo=opentelemetry&logoColor=2DE2E6)
![LTX-Video](https://img.shields.io/badge/LTX--Video-0F1226?style=flat-square)

**Generative AI video-ad system** with a multi-agent pipeline (LLM planner, variant writer, vision reviewer)
- **Self-improving ad optimizer** (Thompson sampling): tests several versions of an ad, moves budget to the winner, and an LLM writes new versions from what worked — `-33% cost per customer` · `+40% customers` vs an even split across 30 simulated markets
- **Crash-proof** fault-tolerant job queue on **PostgreSQL**: workers killed mid-render, `10/10 jobs finished` · `0 duplicate charges`
- **Live node-graph view** of every step in a job: preview re-run steps, a crash, and the reviewer's verdict on each scene
- **Price-guaranteed generation**: quote locked before rendering, cloud and local models side by side, DB-enforced cap, idempotent content-addressed caching
- **MCP server (10 tools)** for other AI agents, with **OpenTelemetry** tracing and signed webhooks

### ▸ [AI Auto Trader → Robinhood](https://github.com/ggmaddr/automate-ml-trading-hidden-markov) &nbsp;`Jul 2026 — Present`

<img src="./assset/robinhood-auto-trader-demo.png" alt="AI Auto Trader demo" width="560" />

![Python](https://img.shields.io/badge/Python-0F1226?style=flat-square&logo=python&logoColor=2DE2E6)
![SQL](https://img.shields.io/badge/SQL-0F1226?style=flat-square&logo=postgresql&logoColor=2DE2E6)
![MCP](https://img.shields.io/badge/MCP-0F1226?style=flat-square&logo=anthropic&logoColor=2DE2E6)
![Pydantic](https://img.shields.io/badge/Pydantic-0F1226?style=flat-square&logo=pydantic&logoColor=2DE2E6)
![HMM](https://img.shields.io/badge/Hidden_Markov_Models-0F1226?style=flat-square)

**Automated trading system for Robinhood** with LLM agents, Hidden Markov Models and real-time market data
- RAG + long-term agent memory across market research with vector embeddings and reranking
- Multi-agent orchestration — research and execution agents behind **safety guardrails**
- AI observability with model/agent telemetry and **130+ pytest** unit tests

### ▸ [Autonomous Traders Lab](https://github.com/ggmaddr/Autonomous-Traders-Lab)

<img src="./assset/autonomous-traders-lab.png" alt="Autonomous Traders Lab architecture" width="560" />

![Python](https://img.shields.io/badge/Python-0F1226?style=flat-square&logo=python&logoColor=2DE2E6)
![OpenAI](https://img.shields.io/badge/OpenAI_SDK-0F1226?style=flat-square&logo=openai&logoColor=2DE2E6)
![AsyncIO](https://img.shields.io/badge/AsyncIO-0F1226?style=flat-square&logo=python&logoColor=2DE2E6)

**Multi-agent AI trading system** with 8 collaborative AI agents under MCP
`37% better decisions` · `55% cost reduction` · `4× faster execution (0.6s)` · `99.9% uptime`

### ▸ [SimEarth — iOS Climate Science Simulator](https://github.com/ggmaddr/Stochastic-Earth-Climate-Simulator)

<img src="./assset/simearth-demo.png" alt="SimEarth demo" width="320" />

![Swift](https://img.shields.io/badge/Swift-0F1226?style=flat-square&logo=swift&logoColor=FF3CAC)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0F1226?style=flat-square&logo=swift&logoColor=FF3CAC)
![Markov](https://img.shields.io/badge/Markov_Chain-0F1226?style=flat-square)

Interactive climate simulator inferring the impact of **11 policy levers** (carbon tax, EV adoption) on **20 climate & socioeconomic variables** (temperature, sea level, GDP) — a **stochastic Markov chain engine** with 4 feedback loops, 5 climate oscillations and 6 random external events.

### ▸ [Galleria Heist](https://github.com/ggmaddr/Galleria-Heist-iOS-gamePlaykit)
![Swift](https://img.shields.io/badge/Swift-0F1226?style=flat-square&logo=swift&logoColor=FF3CAC)
![SpriteKit](https://img.shields.io/badge/SpriteKit-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)
![GameplayKit](https://img.shields.io/badge/GameplayKit-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)

Premium iOS mind-twist game — recover a diamond through physics-based puzzles. **GameplayKit state machine** architecture; SpriteKit rendering optimized with **node pooling, spatial collision and Bezier path generation**.

### ▸ [AR iOS Ghosts With Jobs](https://github.com/ggmaddr/iOS-Swift-AR-Ghost-Hunter-with-CoreML)
![ARKit](https://img.shields.io/badge/ARKit-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)
![RealityKit](https://img.shields.io/badge/RealityKit-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)
![CoreMotion](https://img.shields.io/badge/CoreMotion-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)

iOS AR comedy game — **Kalman-filtered motion control** for tilt, shake and rotation at 60Hz, adaptive ghost spawning state machines, CoreHaptics patterns and SwiftUI overlays.

### ▸ [MotionCoach — Advanced ML Motion Tracker](https://github.com/ggmaddr/CoreML-MotionCoach---Advanced-Activity-Tracking-App)
![Swift](https://img.shields.io/badge/Swift-0F1226?style=flat-square&logo=swift&logoColor=FF3CAC)
![CoreML](https://img.shields.io/badge/CoreML-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)
![MapKit](https://img.shields.io/badge/MapKit-0F1226?style=flat-square&logo=apple&logoColor=FF3CAC)

iOS fitness app with a CoreML activity classifier — `85% accuracy` · sensor fusion with Kalman filtering: `+50% route accuracy` · `−50% battery use`

### ▸ [ML Trash Sorting](https://github.com/realdarter/Trash-Classification)
![Python](https://img.shields.io/badge/Python-0F1226?style=flat-square&logo=python&logoColor=FFD319)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0F1226?style=flat-square&logo=tensorflow&logoColor=FFD319)
![Flask](https://img.shields.io/badge/Flask-0F1226?style=flat-square&logo=flask&logoColor=FFD319)

CNN-based **ResNet-50** classifier for 5+ waste types — `98% accuracy`

<details>
<summary><b>▸ more builds</b> — Cipher Chat · A* Puzzle Solver · Real-Time Crypto · 3D FPS Shooting Legends</summary>

- **[Cipher Chat](https://github.com/ggmaddr/CipherChat)** — real-time messaging with WebSocket, GraphQL, Prisma, MongoDB and a GPT-4 bot; Three.js UI
- **[Automatic A* Puzzle Solver](https://github.com/ggmaddr/AI-Computer-Vision-Water-Puzzle-Solver-)** — OpenCV + A* robot: `≤2s solves` · `70% smaller search space` · `100% accuracy`
- **[Real-Time Crypto Tracker](https://github.com/ggmaddr/crypto-real-time)** — React + MySQL dashboard on the CoinGecko API
- **[3D FPS Shooting Legends](https://github.com/ggmaddr/3D-FPS-Shooting-Legends/tree/main)** — Unreal Engine 5 shooter with autonomous AI squads

</details>

---

## `> cat experience.log`

**▸ Centric Software** *(Dassault Systèmes)* — Software Engineer · May 2024 – Present · San Jose, CA
- AI-powered PLM platform serving **800+ global enterprise clients** (LVMH, Hermès, Balenciaga, Uniqlo, Starbucks, Under Armour)
- Query response times **7×–20× faster** for **5,000+ concurrent users**; archiving pipeline **60% faster**; recursive lookups **90% faster**
- Distributed system on RabbitMQ, Kafka and Zookeeper; CI/CD with Docker + Jenkins

**▸ Spectrum** *(Charter Communications)* — Software Engineer Intern · Feb – May 2024 · Charlotte, NC
- Enrollment and compliance records tracking for **10M+ users**

**▸ Presight.IO** — Software Engineer Intern · Jun – Sept 2023 · Seattle, WA
- Multi-agent econometric simulations for **80+ e-commerce stores**, **70% predictive accuracy** (PyMC, PyTensor, NumPy)

**▸ SuperAlign** — Software Engineer Intern · Mar – Jun 2023 · Santa Clara, CA
- Integrated finance ML models into a full-stack platform with React, REST APIs and Go

---

## `> inventory --all`

**Languages**
![Java](https://img.shields.io/badge/Java-0F1226?style=for-the-badge&logo=openjdk&logoColor=2DE2E6)
![Python](https://img.shields.io/badge/Python-0F1226?style=for-the-badge&logo=python&logoColor=2DE2E6)
![JavaScript](https://img.shields.io/badge/JavaScript-0F1226?style=for-the-badge&logo=javascript&logoColor=2DE2E6)
![TypeScript](https://img.shields.io/badge/TypeScript-0F1226?style=for-the-badge&logo=typescript&logoColor=2DE2E6)
![Swift](https://img.shields.io/badge/Swift-0F1226?style=for-the-badge&logo=swift&logoColor=2DE2E6)
![Go](https://img.shields.io/badge/Go-0F1226?style=for-the-badge&logo=go&logoColor=2DE2E6)
![Kotlin](https://img.shields.io/badge/Kotlin-0F1226?style=for-the-badge&logo=kotlin&logoColor=2DE2E6)
![C++](https://img.shields.io/badge/C++-0F1226?style=for-the-badge&logo=cplusplus&logoColor=2DE2E6)
![C#](https://img.shields.io/badge/C%23-0F1226?style=for-the-badge&logo=dotnet&logoColor=2DE2E6)

**AI / ML**
![Claude](https://img.shields.io/badge/Claude-0F1226?style=for-the-badge&logo=anthropic&logoColor=FF3CAC)
![MCP](https://img.shields.io/badge/MCP-0F1226?style=for-the-badge&logo=anthropic&logoColor=FF3CAC)
![OpenAI](https://img.shields.io/badge/OpenAI-0F1226?style=for-the-badge&logo=openai&logoColor=FF3CAC)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-0F1226?style=for-the-badge&logo=googlecloud&logoColor=FF3CAC)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0F1226?style=for-the-badge&logo=tensorflow&logoColor=FF3CAC)
![PyTorch](https://img.shields.io/badge/PyTorch-0F1226?style=for-the-badge&logo=pytorch&logoColor=FF3CAC)
![CoreML](https://img.shields.io/badge/CoreML-0F1226?style=for-the-badge&logo=apple&logoColor=FF3CAC)
![OpenCV](https://img.shields.io/badge/OpenCV-0F1226?style=for-the-badge&logo=opencv&logoColor=FF3CAC)
![NumPy](https://img.shields.io/badge/NumPy-0F1226?style=for-the-badge&logo=numpy&logoColor=FF3CAC)

**Backend & Distributed Systems**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0F1226?style=for-the-badge&logo=springboot&logoColor=FFD319)
![Node.js](https://img.shields.io/badge/Node.js-0F1226?style=for-the-badge&logo=nodedotjs&logoColor=FFD319)
![Flask](https://img.shields.io/badge/Flask-0F1226?style=for-the-badge&logo=flask&logoColor=FFD319)
![GraphQL](https://img.shields.io/badge/GraphQL-0F1226?style=for-the-badge&logo=graphql&logoColor=FFD319)
![Kafka](https://img.shields.io/badge/Apache_Kafka-0F1226?style=for-the-badge&logo=apachekafka&logoColor=FFD319)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0F1226?style=for-the-badge&logo=rabbitmq&logoColor=FFD319)
![Zookeeper](https://img.shields.io/badge/Zookeeper-0F1226?style=for-the-badge&logo=apache&logoColor=FFD319)

**Data, Cloud & DevOps**
![AWS](https://img.shields.io/badge/AWS-0F1226?style=for-the-badge&logo=amazonwebservices&logoColor=3DFF8A)
![Azure](https://img.shields.io/badge/Azure-0F1226?style=for-the-badge&logo=microsoftazure&logoColor=3DFF8A)
![Docker](https://img.shields.io/badge/Docker-0F1226?style=for-the-badge&logo=docker&logoColor=3DFF8A)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0F1226?style=for-the-badge&logo=kubernetes&logoColor=3DFF8A)
![Jenkins](https://img.shields.io/badge/Jenkins-0F1226?style=for-the-badge&logo=jenkins&logoColor=3DFF8A)
![SQL Server](https://img.shields.io/badge/SQL_Server-0F1226?style=for-the-badge&logo=microsoftsqlserver&logoColor=3DFF8A)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F1226?style=for-the-badge&logo=postgresql&logoColor=3DFF8A)
![MongoDB](https://img.shields.io/badge/MongoDB-0F1226?style=for-the-badge&logo=mongodb&logoColor=3DFF8A)
![Git](https://img.shields.io/badge/Git-0F1226?style=for-the-badge&logo=git&logoColor=3DFF8A)

**Frontend & Games**
![React](https://img.shields.io/badge/React-0F1226?style=for-the-badge&logo=react&logoColor=8B5CF6)
![Next.js](https://img.shields.io/badge/Next.js-0F1226?style=for-the-badge&logo=nextdotjs&logoColor=8B5CF6)
![Three.js](https://img.shields.io/badge/Three.js-0F1226?style=for-the-badge&logo=threedotjs&logoColor=8B5CF6)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0F1226?style=for-the-badge&logo=swift&logoColor=8B5CF6)
![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-0F1226?style=for-the-badge&logo=unrealengine&logoColor=8B5CF6)

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Press+Start+2P&size=12&duration=1&pause=900&color=FFD319&center=true&vCenter=true&width=400&lines=INSERT+COIN+TO+CONTINUE;+" alt="INSERT COIN TO CONTINUE" />

</div>

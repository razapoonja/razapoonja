<p align="center">
  <img src="assets/header.svg" alt="Raza Ali Poonja, AI Solutions Architect" width="100%">
</p>

<p align="center">
  <a href="https://razapoonja.com"><img src="https://img.shields.io/badge/Portfolio-razapoonja.com-0d9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/razapoonja/"><img src="https://img.shields.io/badge/LinkedIn-razapoonja-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://medium.com/@razapoonja"><img src="https://img.shields.io/badge/Medium-razapoonja-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://calendly.com/razapoonja/30min"><img src="https://img.shields.io/badge/Book_a_call-30_min-006BFF?style=for-the-badge&logo=calendly&logoColor=white" alt="Book a 30-minute call"></a>
  <a href="mailto:razapoonja@gmail.com"><img src="https://img.shields.io/badge/Email-razapoonja%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.upwork.com/freelancers/~01b1107cacd6365655"><img src="https://img.shields.io/badge/Upwork-Hire_me-14A800?style=for-the-badge&logo=upwork&logoColor=white" alt="Upwork"></a>
  <a href="https://stackoverflow.com/users/5603861/raza-ali-poonja"><img src="https://img.shields.io/badge/Stack_Overflow-1.1k_rep-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow"></a>
  <a href="https://app.lfx.dev/u/razapoonja"><img src="https://img.shields.io/badge/Linux_Foundation-LFX_profile-003366?style=for-the-badge&logo=linuxfoundation&logoColor=white" alt="Linux Foundation LFX profile"></a>
</p>

<p align="center">
  <img src="assets/impact.svg" alt="10+ years building software, 12 to 15 person team led, 60+ vulnerabilities reported, 665k reached on Stack Overflow" width="100%">
</p>

## 👋 About me

I'm an AI solutions architect with 10+ years in backend engineering, cloud and security. I build agentic AI and RAG systems that run on-premise, for teams that can't send their data to a cloud API, and the event-driven backends underneath them. I work across the whole system: frontend, backend, DevOps, security and AI integration.

- 🏗️ **Now:** Solutions Architect at [Eduarise](https://eduarise.com), building AR learning products for children
- 🤖 **Before:** end-to-end solutions architect on **FinBlade.ai**, ICS Arabia's on-prem document intelligence platform shown at **Black Hat MEA 2024**
- 👥 **Led a 12–15 person team** at Al Nafi across frontend, backend, DevOps, networking and SEO
- 🔐 **Security:** reported 60+ vulnerabilities in production systems and coordinated SOC 2 Type 2 audits
- 🌱 **Open source:** 19 merged PRs across Laravel, Google OSV-SCALIBR, Prometheus, RabbitMQ, Shopware, Bagisto, Predis, Valkey, php-amqplib, amqplib and Tesseract, plus a fix in Redis's rueidis
- 💬 **Ask me about** on-prem LLMs, RAG, RabbitMQ pipelines, Kubernetes and SOC 2
- ⚡ **Fun fact:** won the Karachi Youth Competition in 2016 with an autonomous fire-fighting robot

## 🌍 Open-source contributions

**19 merged pull requests across 14 projects**, plus a commit in Redis's own Go client. They range from the Laravel framework to the Redis and RabbitMQ client libraries. Listed as a contributor to 11 Linux Foundation projects, including Prometheus, Kubernetes and PyTorch, on my [LFX profile](https://app.lfx.dev/u/razapoonja).

| Project | Contribution | Status |
| :-- | :-- | :-: |
| <img src="https://github.com/laravel.png" width="16" alt=""> **[laravel/go-framework](https://github.com/laravel/go-framework)** | [#528](https://github.com/laravel/go-framework/pull/528) Keep plural acronyms together in `str`, so `APIs` and `TagIDs` no longer become `ap_is` and `tag_i_ds`. Merged by Taylor Otwell. | ![merged](https://img.shields.io/github/pulls/detail/state/laravel/go-framework/528?style=flat-square&label=) |
| <img src="https://github.com/google.png" width="16" alt=""> **[google/osv-scalibr](https://github.com/google/osv-scalibr)** | [#2740](https://github.com/google/osv-scalibr/pull/2740) Follow `--requirement` includes in pip requirements files. Only `-r` was followed, so packages in files included with the long form were never scanned. | ![merged](https://img.shields.io/github/pulls/detail/state/google/osv-scalibr/2740?style=flat-square&label=) |
| <img src="https://github.com/prometheus.png" width="16" alt=""> **[prometheus/client_python](https://github.com/prometheus/client_python)** | [#1278](https://github.com/prometheus/client_python/pull/1278) Keep histogram and summary sample suffixes out of name escaping. With the `dots` or `values` escaping scheme the `_bucket`, `_sum` and `_count` suffixes were escaped too, so sample names no longer matched their metric family. | ![merged](https://img.shields.io/github/pulls/detail/state/prometheus/client_python/1278?style=flat-square&label=) |
| <img src="https://github.com/shopware.png" width="16" alt=""> **[shopware/shopware](https://github.com/shopware/shopware)** | [#24123](https://github.com/shopware/shopware/pull/24123) Accept current Vietnamese and Cambodian postal codes. Vietnam moved to 5 digits in 2018 and Cambodia now uses 6, but the default patterns still expected the old lengths, so every current postal code in both countries was rejected. | ![merged](https://img.shields.io/github/pulls/detail/state/shopware/shopware/24123?style=flat-square&label=) |
| <img src="https://github.com/bagisto.png" width="16" alt=""> **[bagisto/bagisto](https://github.com/bagisto/bagisto)** | Five fixes so the Laravel e-commerce platform accepts real international customer data: street addresses in every script ([#11642](https://github.com/bagisto/bagisto/pull/11642)), the new alphanumeric Brazilian CNPJ ([#11640](https://github.com/bagisto/bagisto/pull/11640)), Japanese invoice numbers with the `T` prefix ([#11639](https://github.com/bagisto/bagisto/pull/11639)), Chinese social credit codes with letters ([#11638](https://github.com/bagisto/bagisto/pull/11638)) and Montenegrin, Malaysian and Turkish tax numbers ([#11650](https://github.com/bagisto/bagisto/pull/11650)). | ![merged](https://img.shields.io/badge/5_merged-8957e5?style=flat-square) |
| <img src="https://github.com/predis.png" width="16" alt=""> **[predis/predis](https://github.com/predis/predis)** | [#1790](https://github.com/predis/predis/pull/1790) Parse RESP3 big numbers without needing the `bcmath` extension. | ![merged](https://img.shields.io/github/pulls/detail/state/predis/predis/1790?style=flat-square&label=) |
| <img src="https://github.com/valkey-io.png" width="16" alt=""> **[valkey-io/valkey-go](https://github.com/valkey-io/valkey-go)** | [#250](https://github.com/valkey-io/valkey-go/pull/250) Keep integer map keys in `ToAny`, `AsStrMap` and `AsIntMap`. They were turned into `""` or skipped, so replies like `LATENCY HISTOGRAM` lost their buckets without an error. | ![merged](https://img.shields.io/github/pulls/detail/state/valkey-io/valkey-go/250?style=flat-square&label=) |
| <img src="https://github.com/redis.png" width="16" alt=""> **[redis/rueidis](https://github.com/redis/rueidis)** | [bcd2d6a](https://github.com/redis/rueidis/commit/bcd2d6a) The same integer map key fix, synced into Redis's official Go client by its maintainer under my authorship ([#1088](https://github.com/redis/rueidis/pull/1088)). | ![landed](https://img.shields.io/badge/landed_on_main-8957e5?style=flat-square) |
| <img src="https://github.com/rabbitmq.png" width="16" alt=""> **[rabbitmq/amqp091-go](https://github.com/rabbitmq/amqp091-go)** | [#474](https://github.com/rabbitmq/amqp091-go/pull/474) Read `L` field values as signed 64-bit integers in RabbitMQ's official Go client. A message with a large integer header from py-amqp or Celery closed the consumer's connection, and did it again on every redelivery. | ![merged](https://img.shields.io/github/pulls/detail/state/rabbitmq/amqp091-go/474?style=flat-square&label=) |
| <img src="https://github.com/php-amqplib.png" width="16" alt=""> **[php-amqplib/php-amqplib](https://github.com/php-amqplib/php-amqplib)** | Two fixes to the PHP RabbitMQ client for headers written by other clients: encode float and double values in field tables, which used to throw `Unsupported type` and broke republishing to retry and dead-letter queues ([#1255](https://github.com/php-amqplib/php-amqplib/pull/1255)), and read `L` values as signed 64-bit integers ([#1256](https://github.com/php-amqplib/php-amqplib/pull/1256)). | ![merged](https://img.shields.io/badge/2_merged-8957e5?style=flat-square) |
| <img src="https://github.com/amqp-node.png" width="16" alt=""> **[amqp-node/amqplib](https://github.com/amqp-node/amqplib)** | [#880](https://github.com/amqp-node/amqplib/pull/880) Decode AMQP field values tagged `L` as signed 64-bit integers. | ![merged](https://img.shields.io/github/pulls/detail/state/amqp-node/amqplib/880?style=flat-square&label=) |
| <img src="https://github.com/tesseract-ocr.png" width="16" alt=""> **[tesseract-ocr/tessdata_contrib](https://github.com/tesseract-ocr/tessdata_contrib)** | [#12](https://github.com/tesseract-ocr/tessdata_contrib/pull/12) **urd_naw**, an Urdu OCR model trained on 12,748 image-text pairs with about 73% character-level accuracy, beating Tesseract's default Urdu model. | ![merged](https://img.shields.io/github/pulls/detail/state/tesseract-ocr/tessdata_contrib/12?style=flat-square&label=) |
| <img src="https://github.com/4ndersonLin.png" width="16" alt=""> **[awesome-cloud-security](https://github.com/4ndersonLin/awesome-cloud-security)** | [#19](https://github.com/4ndersonLin/awesome-cloud-security/pull/19) Added free and paid courses, bootcamps, trainings and certifications. | ![merged](https://img.shields.io/github/pulls/detail/state/4ndersonLin/awesome-cloud-security/19?style=flat-square&label=) |
| <img src="https://github.com/dimaslanjaka.png" width="16" alt=""> **[git-command-helper](https://github.com/dimaslanjaka/git-command-helper)** | [#205](https://github.com/dimaslanjaka/git-command-helper/pull/205) Fixed an argument injection in `git clone`: a remote URL starting with `-` was read as a git option and could run commands. | ![merged](https://img.shields.io/github/pulls/detail/state/dimaslanjaka/git-command-helper/205?style=flat-square&label=) |
| <img src="https://github.com/chenjj.png" width="16" alt=""> **[CORScanner](https://github.com/chenjj/CORScanner)** | [#4](https://github.com/chenjj/CORScanner/pull/4) Fixed terminal output colors on Windows. | ![merged](https://img.shields.io/github/pulls/detail/state/chenjj/CORScanner/4?style=flat-square&label=) |

## 🧠 How I build private AI

A typical on-prem document AI pipeline I design: every file is scanned before it's stored, no message is lost between services, and the LLM never leaves the customer's hardware.

```mermaid
flowchart TB
    subgraph IN["📥 Ingest: nothing unsafe gets in, nothing gets lost"]
        direction LR
        U([📄 Upload]) --> S[ScanGuard<br/>YARA · under 100 ms] --> O[(Transactional<br/>outbox)] --> R{{RabbitMQ<br/>workflow engine}} --> OCR[OCR] --> E[Embeddings] --> V[(Qdrant)]
        R -. failures .-> D[Dead-letter queue<br/>+ replay]
    end
    subgraph ASK["💬 Ask: answers stay on the customer's hardware"]
        direction LR
        Q([❓ Question]) --> G[LangGraph<br/>agent] --> L[Self-hosted LLM<br/>Ollama on GPU] --> A([⚡ Streamed answer<br/>SSE])
        G --> K[(Knowledge<br/>graph)]
        M[📈 Prometheus<br/>+ Grafana] -. cost · tokens · latency .-> L
    end
    IN == indexed context ==> ASK
    classDef core fill:#0f2f3a,stroke:#2dd4bf,color:#e2e8f0
    classDef io fill:#052e2b,stroke:#22c55e,color:#bbf7d0
    class S,O,R,OCR,E,V,D,G,L,K,M core
    class U,Q,A io
    style IN fill:#07131f,stroke:#14b8a6,color:#5eead4
    style ASK fill:#07131f,stroke:#14b8a6,color:#5eead4
```

## 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ FinBlade.ai</h3>
      <p>ICS Arabia's privacy-first, on-prem AI document intelligence platform, shown at Black Hat MEA 2024. I was the solutions architect end to end, responsible for fast, scalable pipelines.</p>
      <ul>
        <li>Agentic RAG on LangChain, LangGraph, knowledge graphs and Qdrant</li>
        <li>Self-hosted open-weight LLMs on GPUs, Kubernetes in production</li>
        <li>RabbitMQ workflow engine with outbox, dead-letter queue and idempotent retries</li>
        <li>ScanGuard: YARA malware scan on every upload in under 100 ms</li>
        <li>Prometheus and Grafana dashboards for LLM cost, tokens and latency</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔤 urd_naw Urdu OCR</h3>
      <p>An Urdu OCR model for Tesseract, now in the official <a href="https://github.com/tesseract-ocr/tessdata_contrib">tessdata_contrib</a> repository. Trained on 12,748 image-text pairs, contributed on behalf of Nawadiraat.</p>
      <h3>📖 Aalami Lughaat</h3>
      <p>A multilingual dictionary for <a href="https://nawadiraat.org">Nawadiraat</a> covering Urdu, Arabic, English, Persian and Pakistani languages. I led architecture and DevOps, and <a href="https://www.youtube.com/watch?v=1sY7GHHfXII">Geo News covered the launch</a>.</p>
      <h3>🎓 Al Nafi platforms</h3>
      <p>Website, LMS with video on demand and browser-based Linux labs, live streaming and a data lake on AWS, connected into one system with four payment gateways.</p>
    </td>
  </tr>
</table>

## ✍️ Writing

- [What a production-grade RAG pipeline looks like, from upload to search](https://medium.com/@razapoonja/what-a-production-grade-rag-pipeline-looks-like-from-upload-to-search-317536e99939): designing RAG for about a million files a day, from storage, queues and malware scanning to parsing, embeddings, permissions and monitoring.
- [Big O notation, explained so simply you'll never forget it](https://medium.com/@razapoonja/big-o-notation-explained-so-simply-youll-never-forget-it-13b0725a1b05): how to judge the way code slows down as its input grows.

More on [Medium](https://medium.com/@razapoonja).

## 🎤 On stage

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="assets/talks/blackhat.jpg" alt="Raza at the FinBlade.ai booth, Black Hat MEA 2024" width="100%"><br>
      <b>Black Hat MEA 2024</b><br><sub>Exhibitor · Riyadh, Saudi Arabia</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/talks/avanza.jpg" alt="Security training session at Avanza Innovations" width="100%"><br>
      <b>Security for Developers</b><br><sub>Guest trainer · Avanza Innovations, 2023</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/talks/alnafi.jpg" alt="Raza presenting the Al Nafi technical roadmap" width="100%"><br>
      <b>Al Nafi Technical Roadmap</b><br><sub>Company-wide conference · Karachi, 2022</sub>
    </td>
  </tr>
</table>

## 💬 What collaborators say

<table>
  <tr>
    <td width="50%" valign="top">
      <i>"One of Raza Ali's greatest strengths is his ability to work effectively remotely. He communicated clearly and consistently throughout the project, meeting deadlines even when we were working under tight deadline pressure."</i><br><br>
      <b>Bruce Maclean</b> · <sub>LinkedIn</sub>
    </td>
    <td width="50%" valign="top">
      <i>"I cannot speak highly enough of his exceptional programming and security skills. Raza is a true professional who continuously seeks out new challenges."</i><br><br>
      <b>Touqeer Shah</b> · <sub>LinkedIn</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <i>"He can almost always outclass any mature computer scientist using his technical grasp over latest tech stack."</i><br><br>
      <b>Mohammad Hani</b> · <sub>LinkedIn</sub>
    </td>
    <td width="50%" valign="top">
      <i>"Raza has done outstanding work. He has a good understanding of web applications and he is awesome with programming logics. Will love to work with him again."</i><br><br>
      <b>Mani Singh</b> · <sub>Upwork client</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>More on <a href="https://razapoonja.com/testimonials/">razapoonja.com</a></sub></p>

## 🛠️ Tech stack

**AI and data**

<img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv&theme=dark" alt="Python, PyTorch, TensorFlow, OpenCV">

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Backend**

<img src="https://skillicons.dev/icons?i=django,fastapi,laravel,php,go,rabbitmq,redis,postgres,mysql&theme=dark" alt="Django, FastAPI, Laravel, PHP, Go, RabbitMQ, Redis, PostgreSQL, MySQL">

**Frontend**

<img src="https://skillicons.dev/icons?i=vue,nuxtjs,ts,tailwind&theme=dark" alt="Vue, Nuxt, TypeScript, Tailwind CSS">

**Cloud, DevOps and observability**

<img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,githubactions,prometheus,grafana,nginx,linux&theme=dark" alt="AWS, Docker, Kubernetes, GitHub Actions, Prometheus, Grafana, Nginx, Linux">

## 🏅 Certifications

[![CKAD](https://img.shields.io/badge/CKAD-Certified_Kubernetes_Application_Developer-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://www.credly.com/badges/157dec09-8eb7-4244-ba96-e80dd7481a7b)
[![PCA](https://img.shields.io/badge/PCA-Prometheus_Certified_Associate-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://www.credly.com/badges/20a228c9-334f-415b-ad59-39cc56de20d8)
![Google Cybersecurity](https://img.shields.io/badge/Google-Cybersecurity_Professional-4285F4?style=for-the-badge&logo=google&logoColor=white)
![DevOps on AWS](https://img.shields.io/badge/AWS-DevOps_on_AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)

## 🔐 Security

- Coordinated **SOC 2 Type 2** audits: controls, evidence, vendor risk reviews, a business impact analysis and a third-party penetration test
- Reported vulnerabilities through bug bounty programs at **Grammarly**, **Edmodo**, **Boozt**, **JustPark**, **Workana** and **Readme.io**
- Guest trainer at Avanza Innovations on the **OWASP Top 10**, recon and DevSecOps · [TryHackMe](https://tryhackme.com/p/razapoonja) top 9%

<p align="center">
  <img src="assets/timeline.svg" alt="Career timeline: 2016 Full Stack Developer, 2017 Lead Developer at OctaDev, 2021 Blockchain Developer at Avanza Innovations, 2022 Principal Architect at Al Nafi, 2023 Senior Development Consultant at TGD Limited, 2024 AI Solutions Architect at ICS Arabia, 2026 Solutions Architect at Eduarise" width="100%">
</p>

---

<p align="center">
  <b>Hiring for a remote AI, backend or DevOps role, or need an architect for a project?</b><br>
  <a href="https://calendly.com/razapoonja/30min">Book 30 minutes</a> · <a href="mailto:razapoonja@gmail.com">razapoonja@gmail.com</a> · <a href="https://razapoonja.com">razapoonja.com</a>
</p>

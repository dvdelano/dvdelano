<div align="center">

![David Vitoria Banner](banner.svg)

# David Vitoria

**Solutions Architect · Integration Architect · Agentic AI Engineer**

Santiago, Chile

[![LinkedIn](https://img.shields.io/badge/LinkedIn-david--vitoria-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/david-vitoria-3b305711/)
[![Email](https://img.shields.io/badge/Email-dvdelano@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:dvdelano@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-dvdelano-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/dvdelano)

[About Me](#about-me) · [Tech Stack](#tech-stack) · [Featured Architectures](#featured-architectures) · [Education & Certifications](#education--certifications) · [Contact](#contact)

</div>

---

## About Me

Multicloud **Solutions Architect**, **Integration Architect**, and **Agentic AI Engineer** with **25+ years of experience** delivering enterprise software, cloud-native platforms, large-scale system integration, and digital transformation initiatives across **banking, retail, government, and technology** sectors.

At **Seidor Chile**, I lead the architecture and implementation of cloud-native solutions across **AWS, Google Cloud Platform (GCP), and Microsoft Azure**, design B2B and enterprise integration platforms, develop microservices in **Python** and **Golang**, and build production **multi-agent AI systems** tightly integrated with **SAP** landscapes.

<div align="center">

| 🏛️ **25+ Years** | ☁️ **AWS · GCP · Azure** | 🤖 **Agentic AI + SAP** |
|:---:|:---:|:---:|
| Delivering enterprise software, integration & agile transformation | Cloud-native architectures, Kubernetes, serverless APIs & zero-trust security | Multi-agent copilots & serverless RFC gateways automating 40+ SAP operations |

</div>

---

## Tech Stack

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud_(GCP)-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD?style=flat-square&logo=azurefunctions&logoColor=white)
![Azure APIM](https://img.shields.io/badge/Azure_API_Management-0078D4?style=flat-square)
![Cosmos DB](https://img.shields.io/badge/Azure_Cosmos_DB-0078D4?style=flat-square)
![Key Vault](https://img.shields.io/badge/Azure_Key_Vault-0078D4?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Agentic AI & Workflow Automation**

![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Multi-Agent AI](https://img.shields.io/badge/Multi--Agent_Systems-0F766E?style=flat-square)
![n8n](https://img.shields.io/badge/n8n_(n8n--as--code)-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenClaw](https://img.shields.io/badge/OpenClaw-4F46E5?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-334155?style=flat-square)
![Microsoft Teams](https://img.shields.io/badge/Microsoft_Teams_&_Graph_API-6264A7?style=flat-square&logo=microsoftteams&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Chat_Memory-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Enterprise Integration & SAP**

![SAP](https://img.shields.io/badge/SAP_NetWeaver_RFC_(PyRFC)-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![SAP HANA](https://img.shields.io/badge/SAP_HANA-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![OData](https://img.shields.io/badge/OData_&_BAPIs-0FAAFF?style=flat-square)
![Microservices](https://img.shields.io/badge/Microservices_&_B2B_Integration-1E293B?style=flat-square)

**Software Engineering & DevOps**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go_(Golang)-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions_(CI/CD_&_SAST)-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![BDD Testing](https://img.shields.io/badge/Pytest--BDD_&_Cucumber-2E8555?style=flat-square)

---

## Featured Architectures

The following production architectures are part of an enterprise **Agentic AI & SAP Operations Platform**. Because the source repositories belong to internal enterprise solutions, they are presented below through sanitized architectural diagrams without client identifiers or proprietary data.

### 1. Multi-Agent SAP Basis AI Copilot (`n8n-as-code` & Azure OpenAI)

**Challenge.** SAP Basis engineers needed real-time operational diagnostics (short dumps, background jobs, locks, backups, and transport queues) across multiple isolated customer landscapes without manually logging into SAP GUI—while also automating daily executive health reports that previously took ~30 minutes of manual checks per landscape.

**Architecture & Solution.** Engineered a multi-tenant conversational AI platform managed entirely as TypeScript code (`n8n-as-code`). Messages from **Microsoft Teams** pass through an AI scope validator and hybrid semantic/regex intent parser before being dispatched to **5 domain-specialized AI agents** (*Diagnostics, Workload, Security, Platform, and General*) backed by **Azure OpenAI** and **MongoDB** multi-turn memory. Includes unattended daily PDF executive reporting and automated Microsoft Graph webhook renewal.

```mermaid
flowchart LR
    U["SAP Basis Engineer<br/>Microsoft Teams"] -->|Natural language| GW["n8n Teams Gateway<br/>& Scope Validator"]
    GW --> DR{"5-Domain<br/>Intent Router"}
    DR --> AG["Specialized Agents<br/>Diagnostics · Workload · Security<br/>Platform · General"]
    AG <--> AI["Azure OpenAI<br/>& MongoDB Memory"]
    AG --> APIM["Azure APIM<br/>SAP Gateway"]
    APIM -->|HTML Table / PDF| U
```

**Technologies.** TypeScript · n8n-as-code · Azure OpenAI · MongoDB · Microsoft Teams / Graph API · Azure APIM · Cucumber BDD

---

### 2. Serverless Multi-Tenant SAP Monitoring Engine (`AgenteC16`)

**Challenge.** AI agents and enterprise workflows required unified, low-latency REST access to 40+ SAP NetWeaver Basis transactions (`ST22`, `SM37`, `SM50/SM66`, `SU01`, `DB02/DB12`, `SOST`, `STMS/OT`) across heterogeneous HANA and SQL Server landscapes with strict secret isolation.

**Architecture & Solution.** Built a serverless **Azure Functions v4** gateway in Python interfacing directly with SAP application servers over **PyRFC** (SAP NetWeaver RFC SDK), BAPIs, OData, and `SM69` external OS commands. Uses lazy-loaded transaction modules for fast cold starts, automatic SID-prefix tenant routing, dynamic landscape configuration in **Azure Cosmos DB**, and secret resolution via **Azure Key Vault**, verified with `pytest-bdd` and SAST scanning (`Bandit` & `Gitleaks`).

```mermaid
flowchart LR
    C["AI Agents &<br/>n8n Workflows"] -->|HTTPS| AF["Azure Function App<br/>Option Router & Lazy Loader"]
    AF <--> SEC["Azure Cosmos DB<br/>& Azure Key Vault"]
    AF -->|PyRFC / BAPI / OData| R["SAP Router &<br/>NetWeaver Instances"]
    R -->|Sanitized JSON / PDF| AF
```

**Technologies.** Python · Azure Functions v4 · PyRFC (SAP NW RFC SDK) · Azure Cosmos DB · Azure Key Vault · Pytest-BDD · GitHub Actions SAST

---

### 3. Passwordless Multi-Tenant Agent Authorization Service (`AuthSapBasis`)

**Challenge.** Conversational AI copilots operating across shared and dedicated enterprise channels must dynamically verify which customer tenants and environments (`DEV`, `QAS`, `PRD`) each user is authorized to query—without storing database keys or static credentials.

**Architecture & Solution.** Designed an HTTP-triggered microservice on **Azure Functions (Python 3.11 v2)** fronted by **Azure API Management (APIM)**. Authenticates to **Azure Cosmos DB** exclusively via **Azure Managed Identity (`DefaultAzureCredential`)**, enforcing passwordless RBAC and cross-partition multi-criteria authorization lookups in real time.

```mermaid
flowchart LR
    W["Agent Workflow /<br/>Client"] -->|POST + APIM Key| APIM["Azure API<br/>Management"]
    APIM --> FA["Azure Function v2<br/>AuthSapBasis (Python 3.11)"]
    FA -->|Managed Identity RBAC| DB[("Azure Cosmos DB<br/>Auth Container")]
```

**Technologies.** Python 3.11 · Azure Functions v2 · Azure Managed Identity (`azure-identity`) · Azure Cosmos DB · Azure APIM · GitHub Actions CI/CD

---

## Education & Certifications

**Academic Degrees & Diplomas**
- **MSc in Computer Software Engineering** — Blekinge Institute of Technology (*Blekinge Tekniska Högskola*), Sweden (2003 – 2004)
- **Diploma in Multicloud Architecture** — Universidad Adolfo Ibáñez (2021 – 2022)
- **Diploma in Investments and Financial Markets** — Universidad de Chile (2013 – 2014)
- **BSc in Computer Software Engineering** — Universidad Técnica Federico Santa María (*UTFSM*) (1993 – 1999)

**Certifications & Honors**
- **Cloud & AI Certifications:** *Reliable Cloud Infrastructure: Design and Process* · *Google Cloud Platform Fundamentals for AWS Professionals* · *Google Prompting Essentials* · *Speed Up Data Analysis and Presentation Building*
- **Scholarships:** *CONICYT Scholarship* · *MINEDUC Scholarship* · *Scuola Italiana Valparaíso Ex-Alunni Scholarship*
- **Languages:** Spanish (Native) · English (Full Professional) · Italian (Full Professional) · Swedish & Hebrew (Elementary)

---

## Contact

Open to connecting on **Multicloud Architecture**, **Enterprise & SAP Integration**, and **Agentic AI Engineering**.

- **LinkedIn:** [linkedin.com/in/david-vitoria-3b305711](https://www.linkedin.com/in/david-vitoria-3b305711/)
- **Email:** [dvdelano@gmail.com](mailto:dvdelano@gmail.com)

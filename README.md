## Hi there, I'm Ioan-Paul Vonica! 👋

### 🎓 Computer Engineering Graduate | ☁️ Software & DevOps Engineer

I graduated in **Computer Engineering** from the Technical University of Cluj-Napoca (**Class of 2026**) and I am a **Software Engineering Intern** at **Flutter UK & Ireland (Betfair Romania Development)**.

I specialize in designing resilient **backend systems** and **distributed architectures**. My passion lies in bridging the gap between low-level system operations and scalable, user-centric applications, whether through **Java Spring Boot microservices**, **Event Streaming**, or **Cloud Infrastructure**.

---

### 🛠️ Technical Arsenal

| **Domain** | **Technologies** |
| :--- | :--- |
| **Languages** | ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=flat&logo=c%2B%2B&logoColor=white) ![SQL](https://img.shields.io/badge/sql-%23003B57.svg?style=flat&logo=postgresql&logoColor=white) |
| **Frameworks & Testing** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=flat&logo=junit5&logoColor=white) ![Mockito](https://img.shields.io/badge/Mockito-78A641?style=flat) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB) |
| **Tools & Platforms** | ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white) ![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat&logo=traefikmesh&logoColor=white) ![NGINX](https://img.shields.io/badge/nginx-%23009639.svg?style=flat&logo=nginx&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=Prometheus&logoColor=white) ![AMQP](https://img.shields.io/badge/AMQP-444444?style=flat) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white) |
| **Concepts** | `Microservices` `Hexagonal Architecture` `CI/CD` `Concurrency` `Event Streaming` `Distributed Systems` |
| **Additional CV Skills** | TypeScript, AWS CloudWatch, CloudFormation, CDK, Lambda, SQS, S3, CloudFront, Route 53, pgvector |

---

### 🔭 Current Flagship Project: AI-Powered Applicant Tracking System (Final Year Project)

I am currently developing my Bachelor's thesis, a **Full Stack CV & Job Management Platform**, designed to revolutionize technical recruitment using NLP and semantic skill-matching.

* **Architecture:** Robust REST API built with **Java 21 & Spring Boot 3.5**, backed by **PostgreSQL** and paired with a modern **React 19 + Vite** frontend.
* **Intelligent Analysis:** Implements automated text extraction from binary files (PDF/DOCX) combined with **PII sanitization** using RegEx and Apache OpenNLP for data privacy.
* **Skill Graph Inference:** Engineered a custom inference engine mapping 202 IT skills (Backend, Frontend, AI, DevOps). It provides explainable matching by filtering noise and applying directional relationships (e.g., `Flask -> Python`) with confidence decay for highly accurate candidate screening.
* **Security & Reliability:** Secured via role-based **JWT Authentication** and local storage persistence, utilizing `LocalCvStorageService` to securely handle and retrieve document binaries without exposing sensitive data.

---

### 🚀 Professional Experience

**Software Development Engineer @ Amazon** *(Nov 2026 - Present)*
* Migrated alerting for Amazon Privacy services (GDPR data access and deletion) to AWS CloudWatch, organizing 30 alarms by service into two composite alarms with full coverage and one clear ticket for each.
* Designed an AWS CDK deployment-gate step that blocks progression if any of 12 batch-job, Lambda, or SQS alarms fires.
* Rolled out 28 updated alarms to seven multi-region deployments in three phases, creating each new alarm before removing the old one to keep monitoring live.
* Retired 12 legacy infrastructure stacks with dry-run previews, required manual confirmation, and safeguards against accidental production deletion.

**Software Engineering Intern @ Flutter UK & Ireland (Betfair Romania Development)** *(Mar 2026 - Present)*
* **Account Migration Service:** Developed a high-throughput migration service using **Java**, **Spring**, and **Elasticsearch**, supporting the migration of **1M+ user accounts** with **55 ms** average processing latency per account.
* **Performance & Observability:** Reduced request volume by **67%** through consolidated reads and bulk writes, and added **Splunk** monitoring for migration events, failures, latency, and throughput.

**DevOps Engineering Intern @ BMW TechWorks Romania** *(Dec 2025 - Feb 2026)*
* **Automation:** Automated the Maven build and **Docker** containerization of layered applications.
* **CI/CD:** Engineered continuous deployment pipelines using **GitHub Actions**, successfully publishing images to the GitHub Container Registry.

**Software Engineering Intern @ Frequentis** *(Jul 2025 - Dec 2025)*
* **Architecture:** Engineered an SNMP metrics gateway in a hexagonal architecture streaming real-time telemetry (200 metrics/s) from 40+ devices.
* **Resilience:** Hardened configuration with JAXB/XSD validation and increased reliability by cutting regression time by 40% using JUnit 5/Mockito.
* **Telemetry:** Exposed operational data via **Prometheus** and published change events over **AMQP**, enabling downstream dashboard processing.

**Lead Cybersecurity Educator @ Google.org** *(Feb 2025 - Jun 2025)*
* Led hands-on seminars on Phishing detection and Authentication (MFA, Password Hardening) for 22+ members.
* Developed reusable training checklists and assessed organizational security postures.

---

### 📂 Featured Projects

#### ⚡ Distributed Energy Management System
*A complex microservices-based platform designed to monitor smart grids.*
- **Stack:** Java Spring Boot, React, Docker, PostgreSQL.
- **Architecture:** Synchronous REST communication routed through a centralized security gateway (JWT) and asynchronous event-driven pipelines.
- **Resilience:** Configured NGINX load balancing and implemented database replication for high availability under variable workloads.

#### ⏱️ Queue Management System
*High-performance concurrent queue simulator.*
- **Stack:** Java, Concurrency (Threads, Locks, Semaphores).
- **Performance:** Implemented `ExecutorService`, `BlockingQueue`, and `CountDownLatch` primitives to ensure safe multi-threaded execution.
- **Metrics:** Achieved measurable reductions in average wait time compared to naive FIFO implementations.

#### Resume Matching Platform
*Java, PostgreSQL (pgvector), React*
- Built a semantic search engine that queries pgvector cosine-similarity indexes over multi-section document embeddings to evaluate candidate profiles and rank them against each job.

#### 🔗 [Volunteer ID - Soul-Bound Token System](https://github.com/DarkMysterio/blockchainacademia2025)
*A decentralized volunteer recognition system built on Ethereum.*
- **Stack:** Solidity, React, Hardhat, IPFS, OpenZeppelin.
- **Innovation:** Issues non-transferable "Soul-Bound" tokens (SBTs) to volunteers for immutable proof of work with GDPR-compliant off-chain data.

---

### 🎓 Education & Certifications

**Technical University of Cluj-Napoca** | Bachelor’s Degree in Computer Engineering *(Sep 2022 – Jul 2026)*
Coursework: Data Structures & Algorithms, Distributed Systems, Operating Systems, Databases, Computer Networks

- AWS Certified Developer – Associate
- Cambridge English: C1 Advanced (CAE)

---

### 📊 GitHub Stats

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=DarkMysterio&show_icons=true&theme=radical&hide=issues" alt="DarkMysterio Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=DarkMysterio&layout=compact&theme=radical" alt="Top Languages" />
</p>

---

<div align="center">

### 📫 Let's Connect!

*Open to opportunities in Backend Engineering, DevOps, and Distributed Systems.*

[<img src="https://img.shields.io/badge/Email-vonicapaul%40yahoo.com-red?style=for-the-badge&logo=gmail" />](mailto:vonicapaul@yahoo.com)
[<img src="https://img.shields.io/badge/LinkedIn-Ioan--Paul%20Vonica-blue?style=for-the-badge&logo=linkedin" />](https://www.linkedin.com/in/ioan-paul-vonica-b21a6b23b/)

</div>

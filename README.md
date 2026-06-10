<div align="center">

# Nithin Amgoth

**Software Engineer · Backend & Full Stack · Distributed Systems**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/amgoth-nithin-625ba2204)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/nithinamgoth7/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nithinamgoth7@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=AmgothNithin&style=for-the-badge&color=0A66C2)](https://github.com/AmgothNithin)

</div>

---

## About Me

I'm a backend and full stack engineer at Tata Consultancy Services, where I've spent the last year building and shipping production systems across three different domains — a government document verification portal, a B2C e-commerce platform, and a professional certification system. I own features end-to-end: from writing the database schema and designing the API to wiring the Angular UI, deploying to production, and fixing whatever breaks in UAT.

Most of what I work on is Java and Spring Boot on the backend, with PostgreSQL and Redis handling persistence and caching. I've worked across the stack — Angular frontends, Spring Security and JWT auth, Quartz-based schedulers that replaced manual ops tasks, and a notification service I built once and reused across two separate platforms. I've also stepped into a module lead role, running daily standups, triaging defects with QA, and joining client calls to gather requirements firsthand.

I take distributed systems seriously. I've used `EXPLAIN ANALYZE` to find slow queries and fix them, built event-driven pipelines with Kafka, and thought through fault tolerance and consistency tradeoffs on systems that handle real traffic. I use AI tools — Copilot, ChatGPT, Claude — every day, and I know how to review and adapt what they generate rather than just paste it in.

---

## What I'm Currently Working On

- 🏗️ **Event-Driven Order Management System** — a production-grade microservices project using Kafka, Spring Boot, PostgreSQL, Redis, and Docker. Order → Payment → Inventory → Notification, all decoupled via Kafka topics with eventual consistency across services.
- 📐 Strengthening system design fundamentals — capacity estimation, consistent hashing, distributed caching, and designing for failure.
- ⚙️ Exploring Kubernetes for container orchestration alongside the Docker setup I already use.

---

## Tech Stack

### Backend
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring MVC](https://img.shields.io/badge/Spring_MVC-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-0A66C2?style=flat-square&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-FF6B35?style=flat-square&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

### Frontend
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### Databases & Caching
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

### Cloud, Tools & DevOps
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

### AI-Assisted Engineering
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=github&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-412991?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-CC785C?style=flat-square&logoColor=white)

---

## Featured Projects

### 🛒 Event-Driven Order Management System
> `Java` `Spring Boot` `Kafka` `PostgreSQL` `Redis` `Docker` `Microservices`

A production-grade distributed system built around event-driven architecture. Five independent Spring Boot microservices — Order, Payment, Inventory, Notification, and a React/Vite frontend — communicate asynchronously via Kafka topics. Each service owns its own PostgreSQL schema and Redis cache layer.

**What's interesting about it:**
- Each service publishes and consumes Kafka events independently — no direct service-to-service HTTP calls
- Eventual consistency across the order lifecycle: place → confirm → reserve inventory → notify
- JWT-secured REST APIs with role-based access on every endpoint
- Full Docker Compose setup — spin up the entire system locally with one command
- Designed with fault tolerance in mind: failed events don't block the main flow

[![Repo](https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AmgothNithin/order-management-system)

---

### 🔍 Face & Signature Classifier
> `Python` `FastAPI` `Flask` `OpenCV` `scikit-learn` `Computer Vision`

Built during my final year to solve a real problem — exam admit cards were being issued with mismatched face photos and signatures due to manual data entry errors. I trained a CV pipeline to detect these mismatches automatically, deployed it as a REST API using FastAPI, and integrated it directly into the live exam application.

**Outcome:** Reduced fraudulent admit card issuance before exam day. Awarded **Best Project of Academic Year 2023–24** across all final-year projects at Vasavi College of Engineering.

[![Repo](https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AmgothNithin/face-signature-classifier)

---

## Production Highlights

| What | Numbers |
|---|---|
| API latency improvement | ~35% reduction via `EXPLAIN ANALYZE`, PostgreSQL indexing, Redis caching |
| Peak traffic handled | 300–500 API requests/min, sustained, no degradation |
| Users secured via JWT auth | 10,000+ Chartered Accountants on UDIN Portal |
| Notification templates built | 5+ dynamic templates, reused across 2 platforms |
| Platforms shipped to production | 3 (document verification, e-commerce, e-learning) |
| Best Project Award | Academic Year 2023–24, Vasavi College of Engineering |

---

## GitHub Stats

<div align="center">

![Nithin's GitHub Stats](https://github-readme-stats.vercel.app/api?username=AmgothNithin&show_icons=true&theme=github_dark&hide_border=true&count_private=true&include_all_commits=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=AmgothNithin&layout=compact&theme=github_dark&hide_border=true&langs_count=8)

![GitHub Streak](https://streak-stats.demolab.com?user=AmgothNithin&theme=github-dark&hide_border=true)

</div>

---

## Certifications

- 🏆 **Best Project Award** — Academic Year 2023–24, Vasavi College of Engineering
- 🤖 **Amazon ML Summer School 2023** — Machine Learning (selected from nationwide applicants)
- ☁️ **AWS Academy Cloud Foundations**

---

## Get In Touch

I'm currently open to backend, full stack, and SDE roles at product companies and startups. If you're building something interesting and want to talk, reach out.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/amgoth-nithin-625ba2204)
[![Email](https://img.shields.io/badge/Email-nithinamgoth7@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nithinamgoth7@gmail.com)

</div>

---

<div align="center">
<sub>Based in Hyderabad, India · Open to remote and hybrid roles</sub>
</div>

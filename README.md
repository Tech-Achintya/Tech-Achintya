# Hi, I'm Achintya Srivastava

**Java Backend Developer · Computer Science and Engineering undergraduate at Chandigarh University**

I build backend systems with Java and Spring Boot. My recent work includes a multi-tenant API gateway that reloads routes without restarting and a student marketplace where a database migration and Redis caching brought median read latency from 400 ms to 150 ms.

[Portfolio](https://achinty.me/) · [LinkedIn](https://www.linkedin.com/in/achintya-srivastava-9a5447326/) · [LeetCode](https://leetcode.com/u/_yeahSure_/) · [Email](mailto:achintya26022006@gmail.com)

## Projects

### 1. GateKeeper — Multi-Tenant API Gateway

Built three Spring Boot microservices for API proxying, tenant administration, and request analytics. Each tenant can configure routes, path rewrites, and upstream timeouts. Redis enforces per-route and per-client IP rate limits, while Kafka propagates route changes without gateway restarts and streams request events into MongoDB for analytics. Deployed on AWS EC2 with Docker, Nginx, and HTTPS.

[Gateway](https://github.com/Tech-Achintya/gateway-microservice-apigateway) · [API Management](https://github.com/Tech-Achintya/api-mangement-microservice-apigateway) · [Analytics](https://github.com/Tech-Achintya/analytics-microservice-apigateway) · [Admin UI](https://tenent-admin-ui.vercel.app/) · [Storefront Demo](https://instruments-e-commerce-gatekeeper-f.vercel.app/)

### 2. E-Exchange — Student Marketplace

Cut median read latency by **62.5% (400 ms → 150 ms)** by migrating from MongoDB to PostgreSQL and adding versioned Redis feed caching with cache stampede protection. Built **43 REST endpoints** with separate student and admin authentication, OTP verification, token revocation, and Lua-based rate limiting. Added asynchronous text and image moderation, an admin review workflow, and **42 unit and security test classes**.

[Source Code](https://github.com/Tech-Achintya/Eexchange) · [Live Demo](https://eexchange.app.achinty.me/)

### 3. Collaborative Workspace — Real-Time Code Editor

Built a browser-based workspace where multiple users can edit the same document concurrently. Used React, Monaco, and Yjs CRDTs for collaborative editing, with Spring Boot, STOMP over WebSocket, and server-sent events for synchronization and workspace updates. Added OAuth 2.0 sign-in and public and private workspace controls.

[Source Code](https://github.com/Tech-Achintya/collaborative-editor) · [Live Demo](https://workspace-collaborative.vercel.app/)

### 4. CUIMS Clear — Browser Extension

A student-built extension for viewing attendance, tracking marks, forecasting semester attendance, and organizing coursework from the browser toolbar. Available for Chrome and Firefox.

[Source Code](https://github.com/Tech-Achintya/CUIMS-CLEAR) · [Chrome Web Store](https://chromewebstore.google.com/detail/amlobigbjldbogimakmfndkdaekcdbkf) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/cuims-clear/)

### 5. CineSearch — Elasticsearch Movie Search

Built a full-stack movie search app to explore how Elasticsearch handles relevance and indexing. It supports autocomplete, fuzzy matching, filters, aggregations, and highlighted results.

[Source Code](https://github.com/Tech-Achintya/elasticsearch-movie-search)

### More Recent Work

| Project | What it explores |
| --- | --- |
| [gRPC E-Commerce](https://github.com/Tech-Achintya/grpc-ecommerce) | E-commerce service communication using gRPC and Protocol Buffers. |
| [Campus Lost & Found](https://github.com/Tech-Achintya/Lost-and-found) | A React, Express, and MongoDB app for reporting and searching campus lost-and-found items. |
| [Student Management System](https://github.com/Tech-Achintya/Student-management-system) | A student management application built with Java and Spring Boot. |
| [Personal Portfolio](https://github.com/Tech-Achintya/Tech-Achintya.github.io) | A React and Vite site deployed to GitHub Pages via GitHub Actions. [Visit site](https://achinty.me/) |

## Experience

**Java Developer Intern · Skill Manthan**  
May–July 2026

- Developed REST API features for product, user, and order modules using Java, Spring Boot, Hibernate, and PostgreSQL.
- Secured endpoints with Spring Security, JWT, role-based access control, BCrypt password hashing, and request validation.
- Reviewed code with teammates and helped diagnose backend defects.

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | Java, C++, JavaScript, Python |
| Backend | Spring Boot, Spring Security, Hibernate, JPA, REST APIs, Node.js, Express.js |
| Databases and caching | PostgreSQL, MySQL, MongoDB, Redis, Lua, Flyway |
| Distributed and real-time systems | Microservices, Apache Kafka, event-driven architecture, WebSocket, STOMP, SSE |
| Cloud and DevOps | AWS EC2, Amazon S3, Docker, Nginx, GitHub Actions |
| Frontend and tools | React, Git, Maven, Gradle, Postman |

## Achievements

- **LeetCode Knight** with a peak contest rating of **1,902**, **1,500+ problems solved**, and **global rank 575** in Weekly Contest 503. [LeetCode profile](https://leetcode.com/u/_yeahSure_/)
- Solved **300+** competitive programming problems on Codeforces. [Contest solutions](https://github.com/Tech-Achintya/CodeForces-Contest)
- Ranked in the **top 1% of 4,000+ students** in the university-level AMCAT.
- **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional**, earned August 2025.

## Education

**Chandigarh University** · B.E. in Computer Science and Engineering  
July 2024–May 2028 (expected) · CGPA **8.01/10**

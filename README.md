<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-light.svg">
  <img src="./assets/profile-header-light.svg" width="100%" alt="Saravanan E S — Java Full Stack Developer at BCT Consulting, Chennai">
</picture>

<p align="center">
  <a href="https://saravanan-portfolio-wine.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Visit_website-536B43?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit my portfolio"></a>
  <a href="mailto:iamsaravanandeveloper@gmail.com"><img src="https://img.shields.io/badge/Email-Let's_talk-BF4A29?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Saravanan"></a>
  <a href="https://leetcode.com/u/Saravanan_ES/"><img src="https://img.shields.io/badge/LeetCode-Saravanan__ES-282828?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="My LeetCode profile"></a>
</p>

## About me

I’m a **Software Developer at BCT Consulting**, based in Chennai. I work with **Java, Spring Boot, React, and PostgreSQL** on enterprise applications for revenue operations, financial accounting, and contractor billing.

My work usually starts with a business rule: how a monthly bill should be calculated, when an approval is allowed, or why two financial records don’t agree. I turn those rules into application logic and follow issues through the frontend, services, and database when something goes wrong.

---

## 🛠 Technical toolkit

**Backend & application development**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-536B43?style=flat-square)
![Spring JDBC](https://img.shields.io/badge/Spring_JDBC-435C35?style=flat-square)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)

**Data & database engineering**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-65724F?style=flat-square)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-465C79?style=flat-square)

**Build, testing & developer tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Apache JMeter](https://img.shields.io/badge/Apache_JMeter-D22128?style=flat-square&logo=apachejmeter&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-292929?style=flat-square&logo=intellijidea&logoColor=white)

---

## 💼 Professional work

### Enterprise workflow & revenue management

**BCT Consulting · Software Developer · July 2025–present**

An enterprise application that connects operational records with billing, collections, financial accounting, and contractor payments. I contribute to backend services, database engineering, and frontend integration across its business modules.

**What I’ve worked on**

- **Monthly contractor billing:** payable calculations involving performance adjustments, penalties, taxes, and electricity recoveries.
- **Revenue operations:** beneficiary and meter workflows, consumption validation, tariff-effective-date logic, and bill generation, correction, and cancellation.
- **Approval workflows:** submission, certification, approval, and cancellation rules across controller, service, and DAO layers, with server-side eligibility checks.
- **Data accuracy:** PostgreSQL procedures, functions, triggers, and reconciliation queries connecting operational and accounting records.
- **Production issues & migration:** investigating billing discrepancies and data mismatches, improving slow application responses, and contributing to schema and data migration across environments.

**Results from this work**

| Delivery | API response time | Load testing |
| :--- | :--- | :--- |
| Features across **7+ modules** | **~1,000 ms → 180 ms** | Up to **500 concurrent requests** |

<details>
<summary><b>Engineering notes — architecture & performance</b></summary>

<br>

```text
React.js
   ↓
Spring Controller → Service → Repository / DAO
                                  ↓
                              Spring JDBC
                                  ↓
                              PostgreSQL
                       Procedures · Functions · Triggers
```

- APIs use DTO validation, centralized exception handling, and JWT with role-based access control.
- Pagination, in-memory lookups, fewer database round trips, and smaller payloads reduced API response time by approximately **82%**.
- Execution-plan analysis, targeted indexing, and rewritten joins and CTEs brought critical query time from **~4.5 seconds to under 700 ms**.
- Migration work included source-to-target validation and resolving cross-schema dependencies across local, testing, and AWS environments.

</details>

*This is professional work; its source code is not part of my public repositories.*

---

## 🚀 Featured public project

### Personal portfolio

**React · Vite · Motion · CSS**

A personal site presenting my experience and enterprise project contributions, with a consolidated project overview and expandable technical details.

- Responsive desktop and mobile layouts, including mobile navigation.
- Interactive API and database performance comparisons.
- Accessible disclosure controls, visible keyboard focus, and reduced-motion support.
- Resume download and direct contact links.

**[Visit the website ↗](https://saravanan-portfolio-wine.vercel.app)** · **[Browse the source ↗](https://github.com/iamsaravanandeveloper/saravanan_portfolio)**

---

## Connect

For developer roles, project discussions, or a technical conversation:

**[iamsaravanandeveloper@gmail.com](mailto:iamsaravanandeveloper@gmail.com)**

[Portfolio](https://saravanan-portfolio-wine.vercel.app) · [LeetCode](https://leetcode.com/u/Saravanan_ES/) · [Public repositories](https://github.com/iamsaravanandeveloper?tab=repositories)

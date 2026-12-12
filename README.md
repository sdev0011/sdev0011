<!-- TODO: replace YOUR-PROFILE and YOUR-EMAIL in the badges below -->
<p align="center">
  <img src="assets/banner.svg" alt="Terminal banner: Satyam, Senior Java Backend Engineer, payments and fintech" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satyadev-m/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sdev30mishra@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=3fb950" alt="Email"></a>
  <img src="https://img.shields.io/badge/Java-Spring%20Boot-3fb950?style=for-the-badge&logo=openjdk&logoColor=white&labelColor=0d1117" alt="Java and Spring Boot">
  <img src="https://img.shields.io/badge/Domain-Payments-f0883e?style=for-the-badge&labelColor=0d1117" alt="Payments">
</p>

## 👨‍💻 About me

```java
public final class AboutMe {

    public static void main(String[] args) {
        var me = Developer.builder()
                .name("Satyadev")
                .role("Senior Java Backend Engineer")
                .experience("5+ years")
                .domain("Payments & Fintech")
                .currentlyAt("BirchStreet")
                .previously(List.of("Finastra", "Xoriant"))
                .speaksFluently(List.of("SWIFT", "ISO 20022"))
                .favouriteBug("the one that only shows up in prod at 2 a.m.")
                .currentlyLearning(List.of("LLM apps", "multi-agent systems", "MCP"))
                .build();

        System.out.println(me); // backend engineer who builds the systems that move money
    }
}
```

## 💳 What I build

<p align="center">
  <img src="assets/flow.svg" alt="Payment flow: SWIFT and ISO 20022 messages into Kafka, processed by Spring Boot services, stored in Hazelcast, MongoDB and Elasticsearch" width="100%">
</p>

- **Payment messaging:** SWIFT and ISO 20022
- **Event-driven microservices:** Spring Boot services talking over Apache Kafka
- **Distributed data:** Hazelcast in-memory grids, MongoDB for payment payloads, Elasticsearch for search across payment types
- **Developer tooling:** an MCP server that connects Jira and GitHub. When a new defect comes in, it finds similar issues fixed in the past, shows how they were fixed and who made the change, which cuts time to resolution

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,kafka,redis,mongodb,elasticsearch,docker,kubernetes,githubactions,py,git&perline=11" alt="Java, Spring, Kafka, Redis, MongoDB, Elasticsearch, Docker, Kubernetes, GitHub Actions, Python, Git">
</p>
<p align="center"><sub>also: Hazelcast · JUnit 5 · SWIFT · ISO 20022</sub></p>

## 📌 Featured

<a href="https://github.com/sdev0011/stream-api-practice-set">
  <img src="assets/card-stream-api.svg" alt="stream-api-practice-set: 20 Java 21 Stream API problems on a payments dataset, Easy to Expert, verified by JUnit 5" width="100%">
</a>

<details>
<summary>Earlier learning projects (2019–2020, Python)</summary>
<br>

| Project | What it is |
|---------|------------|
| [cc-project-2](https://github.com/sdev0011/cc-project-2) | Flask app that encrypts, decrypts and brute-forces classic ciphers (offset, shared key, toy RSA) |
| [simple-blogflask-web-app](https://github.com/sdev0011/simple-blogflask-web-app) | Multi-user blog with auth, CRUD and migrations |
| [hybride_recommendation_system…](https://github.com/sdev0011/hybride_recommendation_system-using-myanimeList-dataset) | Data preparation for an anime recommender |
| [ineuron-assignment](https://github.com/sdev0011/ineuron-assignment) | Python fundamentals coursework |

</details>

## 🌱 Right now

| | |
|---|---|
| 🏗️ **Building** | backend services at BirchStreet |
| 🧠 **Learning** | LLM application engineering, multi-agent systems, MCP, LLM security |
| ⚔️ **Practising** | data structures & algorithms, one pattern at a time |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sdev0011/sdev0011/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sdev0011/sdev0011/output/github-snake.svg">
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/sdev0011/sdev0011/output/github-snake-dark.svg" width="100%">
</picture>

<p align="center"><sub><code>while (alive) { learn(); build(); ship(); }</code></sub></p>

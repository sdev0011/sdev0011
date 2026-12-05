<!-- TODO: check the name and fill in your LinkedIn URL and email at the bottom -->
<p align="center">
  <img src="assets/banner.svg" alt="Terminal banner: Satyam, Senior Java Backend Engineer, payments and fintech" width="100%">
</p>

## 👨‍💻 About me

```java
public final class AboutMe {

    public static void main(String[] args) {
        var me = Developer.builder()
                .name("Satyam")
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

I build backend systems for payments: payment processing, cross-border payment messaging and the distributed infrastructure underneath. Event-driven, distributed, and boring in production, which is the goal.

## 💳 What I work on

- **Payment messaging:** **SWIFT** and **ISO 20022**
- **Event-driven microservices:** Spring Boot services talking over **Apache Kafka**
- **Distributed data:** in-memory data grids with **Hazelcast**; **MongoDB** as a store for payment payloads; **Elasticsearch** for searching across payment types
- **Developer tooling:** an **MCP server** that connects Jira and GitHub. When a new defect comes in, it finds similar issues fixed in the past, shows how they were fixed and who made the change, which cuts time to resolution

## 🛠️ Tech stack

- **Languages:** Java, Python
- **Frameworks:** Spring Boot, JUnit 5
- **Messaging & data:** Apache Kafka, Hazelcast, Redis, MongoDB, Elasticsearch
- **DevOps:** Docker, Kubernetes, GitHub Actions
- **Domain:** SWIFT, ISO 20022, payment processing, distributed systems

## 🌱 Currently learning

- LLM application engineering: building with LLMs, multi-agent systems, MCP, and LLM security
- Sharpening data structures & algorithms

## 📌 Featured

| Project | What it shows |
|---------|---------------|
| [stream-api-practice-set](https://github.com/sdev0011/stream-api-practice-set) | 20 Java 21 Stream API problems on a payments dataset, from `filter` to custom parallel-safe `Collector`s, each checked by JUnit 5 tests |

<details>
<summary>Earlier learning projects (2019–2020, Python)</summary>

- [cc-project-2](https://github.com/sdev0011/cc-project-2): Flask app that encrypts, decrypts and brute-forces classic ciphers (offset, shared key, toy RSA)
- [simple-blogflask-web-app](https://github.com/sdev0011/simple-blogflask-web-app): multi-user blog with auth, CRUD and migrations
- [hybride_recommendation_system-using-myanimeList-dataset](https://github.com/sdev0011/hybride_recommendation_system-using-myanimeList-dataset): data preparation for an anime recommender
- [ineuron-assignment](https://github.com/sdev0011/ineuron-assignment): Python fundamentals coursework

</details>

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · [Email](mailto:YOUR-EMAIL)

# Milan Varghese

Second-year BSc Computer Science & Software Engineering student at Maynooth University, Ireland. Seeking Summer 2027 Software Engineering Internships.

LinkedIn: [linkedin.com/in/milanvarghese55](https://www.linkedin.com/in/milanvarghese55)

I build practical software projects and am aiming for summer software engineering internships.

## Featured projects

| Project | Description |
| --- | --- |
| [HookRelay](https://github.com/milanvarghese55/hookrelay) | Reliable Webhook Delivery & Distributed Job Queue Engine with crash-recovery leases, Stripe-style HMAC-SHA256 signing and secret rotation, exponential backoff with full jitter, a dead-letter queue with replay, per-endpoint circuit breakers, and a live ops dashboard. Workers claim jobs with PostgreSQL `FOR UPDATE SKIP LOCKED`. Verified with 14 tests, including PostgreSQL 16 Testcontainers integration tests, and k6 benchmarks: 855.52 events/s ingest (p95 33.27 ms) and 117.62 deliveries/s end-to-end (p95 110 ms), both at 0.00% errors (Java 21, Spring Boot 3.5, PostgreSQL 16, Flyway, Docker). |
| [FlagLab](https://github.com/milanvarghese55/flaglab) | Feature Flag & A/B Experimentation Engine with deterministic hash bucketing, Caffeine caching, targeting rules, and per-user overrides; async batched JDBC event ingestion with deduplication; and a pure-Java statistical engine (two-proportion z-test, Wilson confidence intervals, Sample Ratio Mismatch check, sample size calculator). Verified with PostgreSQL 16 Testcontainers integration tests and k6 benchmarks: 7,775 req/s evaluation at 4.55 ms p95; 7,054 req/s ingestion at 2.56 ms p95 (Java 21, Spring Boot 3, PostgreSQL 16, Flyway). |
| [115-bus-tracker](https://github.com/milanvarghese55/115-bus-tracker) | Real-Time Irish Transit Tracker & Probabilistic ETA Engine. Live NTA GTFS-RT ingestion, a Redis read-through cache with PostgreSQL fallback, and pure-Java statistical ETA estimators (p50/p90/p95, Student-t / normal mean intervals, and Wilson confidence intervals). The TypeScript board keeps the live timeline, destination ETAs, route filters, favourite stops, and GTFS road-shape map. Verified with 56 TypeScript tests and 21 Java / Testcontainers tests, plus k6: 3,438 req/s on the distribution endpoint at 2.38 ms p95 (TypeScript, React, Express, Leaflet; Java 21, Spring Boot 3.5, PostgreSQL 16, Redis). |
| [SmartSplit](https://github.com/milanvarghese55/SmartSplit) | Group expense & split-bill ledger REST API with exact integer-cent splits, min-cash-flow debt simplification, Flyway SQL migrations, JWT auth, Swagger UI, and 29 JUnit 5 / Mockito tests (Java 21, Spring Boot, SQL). |
| [Algo-visualiser](https://github.com/milanvarghese55/Algo-visualiser) | Interactive algorithms and data-structures visualiser for sorting, pathfinding, and linked lists, stacks, queues, and binary search trees (TypeScript, React, Vite). |
| [Signcam](https://github.com/milanvarghese55/Signcam) | Browser webcam app with real-time ASL fingerspelling detection. |
| [study-planner](https://github.com/milanvarghese55/study-planner) | Exam countdown and weekly study planner built for university modules. |
| [badminton-app](https://github.com/milanvarghese55/badminton-app) | Badminton scorebook with match history and shareable profiles. |
| [generative-art-studio](https://github.com/milanvarghese55/generative-art-studio) | Seeded generative art studio with four algorithms, shareable URLs, and high-res PNG export. |

## Skills / Stack

- **Backend:** Java, Spring Boot, SQL, PostgreSQL, Redis
- **Frontend:** TypeScript, React, Vite
- **Testing:** Software Testing (JUnit 5 / Mockito, Testcontainers), Vitest, k6
- **Git / CI:** Git, GitHub Actions, Docker

## Currently building

Most recent work: [HookRelay](https://github.com/milanvarghese55/hookrelay), a Java Spring Boot webhook delivery and job-queue engine, [FlagLab](https://github.com/milanvarghese55/flaglab), a Java Spring Boot feature flag and A/B experimentation engine, and [115-bus-tracker](https://github.com/milanvarghese55/115-bus-tracker), a real-time Irish transit tracker with a probabilistic ETA engine. Looking for a Summer 2027 software engineering internship.

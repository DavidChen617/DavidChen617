<h1 align="center">Hi, I'm David 👋</h1>

<p align="center">
  Backend engineer in Taipei · C# / .NET by day, learning Go by night<br/>
  I care about what a system does when things go wrong: wrong data, half-finished jobs, and bugs nobody can trace.
</p>

<p align="center">
  <a href="https://davidchen617.github.io/davidlog.io/"><img src="https://img.shields.io/badge/Blog-davidlog-0A66C2?style=flat-square" alt="Blog"/></a>
  <a href="mailto:davish.tw@gmail.com"><img src="https://img.shields.io/badge/Email-davish.tw%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/CKAD-Certified-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="CKAD"/>
</p>

---

### 🔧 What I work on

- **Firewall rule sync platform** (.NET 10, PostgreSQL): workers that pull rules from FortiGate and AlgoSec. Every API response is stored as raw data first, so any sync can be replayed and audited.
- **Finding bugs with benchmarks**: a sync benchmark caught offset paging silently skipping rules. A memory dump traced an OOM to pooled buffers that were never returned (497 MiB → 146 MiB heap).
- **Observability**: OpenTelemetry with Grafana, Loki, Tempo and Prometheus.
- **Now**: learning Go and building small services with goroutines and channels.

### 📦 Open-source libraries

| Library | What it does |
|---|---|
| [Davish.Sendr](https://github.com/DavidChen617/Davish.Sendr) | Lightweight .NET mediator: request/response, commands, async streams, decorator pipelines |
| [Davish.Endpoints](https://github.com/DavidChen617/Davish.Endpoints) | Source-generated endpoint discovery and DI registration for ASP.NET Core Minimal APIs, no reflection |
| [Davish.Result](https://github.com/DavidChen617/Davish.Result) | Result pattern with fluent `Then` composition and structured errors |
| [Davish.JustBdd](https://github.com/DavidChen617/Davish.JustBdd) | Given / When / Then tests on xUnit v3 as plain C# lambdas, with a single-file HTML report |

### 🚀 Projects

- [**eShopX**](https://github.com/DavidChen617/eShopX): e-commerce system. Clean Architecture, CQRS, Outbox + Kafka, hybrid search (BM25 + BGE-M3), self-hosted Kubernetes on AWS with Terraform.
- [**KnowledgeHub**](https://github.com/DavidChen617/KnowledgeHub): knowledge management with semantic search and note linking.
- [**tinydb-c**](https://github.com/DavidChen617/tinydb-c): a relational database engine in C from scratch: B-Tree index with split and merge, 4 KB page buffer pool, and a SQL-like REPL.

### 🧰 Tech

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,go,python,ts,postgres,redis,kafka,docker,kubernetes,terraform,aws,grafana,linux,neovim" alt="Tech stack"/>
</p>

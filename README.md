<div align="center">

<!-- Animated typing header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=800&color=38BDF8&center=true&vCenter=true&width=680&lines=Hi%2C+I'm+Rahul+Kumar+%F0%9F%91%8B;Backend+%26+Systems+Engineer+(Go);Distributed+Systems+%7C+Redis+%7C+Kubernetes;Building+Resilient+Cloud-Native+Infrastructure" alt="Typing intro" />

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=CodeRAHULx&style=for-the-badge&color=38bdf8" alt="Profile views" />

</div>

---

## 🧑‍💻 About Me

```go
package main

type Engineer struct {
	Name      string
	Role      string
	CoreStack []string
	Focus     []string
	Principle string
}

var Rahul = Engineer{
	Name:      "Rahul Kumar",
	Role:      "Backend & Cloud-Native Systems Engineer",
	CoreStack: []string{"Go", "Redis", "Docker", "Kubernetes", "C++", "Linux"},
	Focus: []string{
		"High-concurrency Go services & worker pools",
		"Distributed locks, rate limiting & idempotency with Redis Lua",
		"Zero-trust API security, observability & container orchestration",
	},
	Principle: "Build reliable, observable, race-free systems from first principles.",
}
```

- ⚙️ Designing **production Go backends** with clean `cmd/` & `internal/` architecture, bounded concurrency, and graceful shutdown
- 🔐 Implementing **distributed coordination & security primitives** — atomic Redis Lua scripts, idempotency locks, HMAC-SHA256 signing, and circuit breakers
- ☸️ Shipping **cloud-native infrastructure** — multi-stage distroless containers, Kubernetes (`HPA`, `PDB`, `NetworkPolicy`), Prometheus metrics, and automated CI/CD
- 🌱 Exploring **CNCF / LFX Mentorship** open-source ecosystems in distributed systems, networking, and security

---

## 🛠️ Tech Stack

### Languages
<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
</p>

### Backend, Distributed Systems & Data
<p>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" />
  <img src="https://img.shields.io/badge/WebRTC_Signaling-333333?style=for-the-badge&logo=webrtc&logoColor=white" />
</p>

### Cloud-Native, Containers & DevOps
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</p>

---

## 🚀 Flagship Engineering Projects

### 1. [AegisPay](https://github.com/CodeRAHULx/Razorpayhackthon) — Cloud-Native Payment Security, Idempotency & Fraud-Guard Gateway
> Layered Go payment security gateway built with atomic Redis Lua primitives, bounded concurrency, and full Kubernetes/AWS deployment specs.

- **6-Layer Security Pipeline:** API key & constant-time HMAC-SHA256 replay-window auth, atomic Redis Lua sliding-window rate limiting, distributed `SET NX` idempotency locks with SHA-256 payload digest checks (`409` on conflict, `X-Idempotency-Replay` on retry), Luhn + HMAC PAN tokenization, and Redis velocity fraud scoring.
- **Resilient Async Webhooks:** Bounded Go goroutine worker pool with per-host **Circuit Breaker** (`closed` / `open` / `half_open`), exponential backoff with jitter, Redis Streams audit trail, and Dead Letter Queue (DLQ).
- **Production Operations:** Prometheus `/metrics`, `/healthz` & `/readyz` probes, embedded Swagger/OpenAPI docs (`/docs`), multi-stage distroless `Dockerfile`, Kubernetes manifests (`Deployment`, `HPA`, `PDB`, `NetworkPolicy`), AWS EC2/App Runner guides, and GitHub Actions CI (`-race` + benchmarks).

---

### 2. [SecretProctor (SecureMeet)](https://github.com/CodeRAHULx/secretproctor) — Distributed Proctoring, Signaling & Host Telemetry Engine
> High-integrity meeting and proctoring backend re-architected in modular Go (`cmd/`, `internal/`) with Redis distributed coordination and a native C++ host detector.

- **Node.js → Go Production Migration:** Rebuilt the legacy Node.js/Python backend into clean Go packages (`app`, `config`, `httpapi`, `middleware`, `service`, `storage`, `validation`) with `signal.NotifyContext` graceful shutdown and zero-leak background goroutines.
- **Distributed Coordination & Real-Time Streaming:** Multi-instance room state via Redis distributed locks (`SET NX` + Lua atomic unlock) and Pub/Sub event fanout, plus long-lived SSE signaling & telemetry streams with `http.ResponseController` write-deadline management.
- **Hardened API & Native Integration:** Panic recovery, security headers, `log/slog` structured JSON request logging with `X-Request-ID`, sliding-window rate limiting, `/api/health` & `/api/ready` probes, C++ display-affinity/process telemetry ingestion, distroless multi-stage Docker build, and automated CI.

---

## 📊 GitHub Stats

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=CodeRAHULx&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1630&title_color=38bdf8&icon_color=7dd3fc&count_private=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=CodeRAHULx&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1630&title_color=38bdf8" alt="Top languages" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=CodeRAHULx&theme=tokyonight&hide_border=true&background=0b1630&ring=38bdf8&fire=ffb347&currStreakLabel=7dd3fc" alt="GitHub streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=CodeRAHULx&theme=tokyo-night&hide_border=true&bg_color=0b1630&color=7dd3fc&line=38bdf8&point=ffb347" alt="Contribution graph" />
</div>

---

## 🤝 Connect With Me

<div align="center">
  <a href="https://github.com/CodeRAHULx">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</div>

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1630,50:1e3a8a,100:38bdf8&height=120&section=footer" alt="footer wave" />
</div>

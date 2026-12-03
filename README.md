# 👋 Hi, I'm Chiranth

⚙️ ** Software Engineer | Backend | GenAI **  
📍 India  
🔗 [LinkedIn](https://linkedin.com/in/chiranth-h-chiplunkar)

---

## 🧠 About Me

I'm a Software Engineer at **Deloitte**, primarily working on backend systems and enterprise applications.

My experience spans **Node.js, Python, Go, PostgreSQL, Redis, and React**. I work on REST APIs, database optimization, access control, performance improvements, and application integrations.

I'm particularly interested in backend engineering for **GenAI and LLM-powered applications**, including agentic workflows, semantic search, and AI automation. I also have hands-on full-stack experience, which helps me understand and build applications end to end.

Outside work, I explore system design, database internals, concurrency, and AI through personal projects.

---

## 🚧 Featured Projects

### 🔗 URL Shortener with Real-Time Analytics

A URL shortening service with caching, duplicate detection, and a dashboard for tracking clicks in real time.

- 🔌 REST APIs for creating and redirecting URLs
- 🔢 Base62 encoding with collision handling and persistent storage
- 🚀 Redis caching to reduce database lookups and redirect latency
- 🧵 Bloom filter-based duplicate detection
- 📊 Live analytics updates using Server-Sent Events (SSE)

**Tech:** Go, Gin, PostgreSQL, Redis, React

---

### 🌲 LSM in Action

A Log-Structured Merge-Tree (LSM-Tree) key-value store built from scratch to understand how storage engines work internally.

- 📝 Write-Ahead Log (WAL) for durability
- 🗃️ MemTable and immutable, sorted SSTables
- 🔀 K-way merge compaction with tombstone handling and deduplication
- ✅ Unit and integration tests covering concurrency and crash recovery
- 📚 Built using only the Go standard library, with design notes explaining the implementation

**Tech:** Go

---

### 🖼️ AI Photo Search

A self-hosted photo search application that lets you find images using natural-language descriptions, without depending on image tags or cloud AI services.

- 🔍 Uses CLIP embeddings and cosine similarity to find visually similar photos
- ⚡ Converted CLIP models to ONNX and applied INT8 quantization, reducing model size from 340 MB to 84 MB
- 🧠 Runs inference locally using ONNX Runtime, including on low-resource hardware
- 🔄 Integrates with Immich to automatically index new photos
- 👤 Uses OpenCV Haar cascades for face detection
- 🌐 Includes a FastAPI-based search interface

**Tech:** Python, CLIP, ONNX Runtime, FastAPI, OpenCV, Docker

---

### 🌐 MapReduce in Action

A Master-Worker MapReduce framework built to explore task scheduling, failure handling, and communication between workers.

- 🧭 Task scheduling with heartbeat-based failure detection
- #️⃣ FNV-1a hash-based partitioning across workers
- 🔄 Worker failure detection and recovery
- 📡 Live dashboard for monitoring cluster topology and health
- 🗄️ Simulated shared storage layer for distributed coordination

**Tech:** Go, Docker/Podman, React

---

## 🛠️ Tech Stack

**Languages**  
TypeScript, JavaScript, Python, Go, SQL

**Backend**  
Node.js, Express, FastAPI, Gin, REST APIs  
PostgreSQL, Redis, MongoDB

**Frontend**  
React, Next.js, Redux Toolkit, Tailwind CSS

**AI & Machine Learning**  
LangGraph, LLM Orchestration, RAG  
CLIP, ONNX Runtime, Vector Search  
Milvus, LangFuse, Playwright MCP

**Tools & Infrastructure**  
Jest, Supertest, Git, Docker, Podman, AWS, OpenCV, Postman

---

## 🎯 Areas of Interest

- ⚙️ Backend engineering for GenAI and LLM applications
- 🤖 Agentic workflows and AI automation
- 🏗️ System design and database internals
- 🌐 Distributed systems and concurrency
- 🚀 API performance and optimization

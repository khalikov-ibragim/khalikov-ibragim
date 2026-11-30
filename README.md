# Hi, I'm Ibragim 👋

Linux System Administrator transitioning into DevOps. I build and automate self-hosted infrastructure: CI/CD, containers, Kubernetes, Ansible, and Bash.

[Русская версия](./README.ru.md)

**Commercial DevOps task (October 2026):** built a k3s Job that verifies TLS trust inside a container with a custom CA bundle, published the image and read the result via `kubectl logs`. Details available on request — internal infrastructure is not disclosed here.

## 📬 Contact

- Telegram: `@Gerund1243`
- GitHub: [khalikov-ibragim](https://github.com/khalikov-ibragim) — issues or direct messages
- Location: Saint Petersburg; open to remote work and relocation

---

## 🧰 Tech Stack

- **Linux:** RedOS, Debian, Rocky — systemd, LVM, permissions, package management, CLI
- **Containers & Orchestration:** Docker, Docker Compose, Podman, Kubernetes (k3s), Helm
- **CI/CD:** GitHub Actions, self-hosted runners, linting (yamllint, shellcheck, hadolint), `helm lint`, kubeconform, image build/push, deploy
- **Automation / IaC:** Ansible (playbooks/roles), Bash, systemd
- **Monitoring:** Prometheus, Grafana, Alertmanager, node-exporter, Blackbox Exporter
- **Backend:** Node.js (Express), Python (FastAPI)
- **Databases & Storage:** PostgreSQL, Redis, MinIO (S3)
- **Networking:** Nginx, Traefik (k3s), Cloudflare Tunnel, TLS/PKI, DNS, TCP/IP, iptables, tcpdump
- **Windows:** Active Directory, GPO, Kaspersky Endpoint Security

---

## 📦 Projects

All projects use a similar pipeline workflow:
`push → lint → build → tests → publish to Docker Hub → deploy`.

| Project | Description | Status |
|--------|----------|--------|
| [site_the_sales](https://github.com/khalikov-ibragim/site_the_sales) | E-commerce store: FastAPI, PostgreSQL, nginx, JWT; k3s deploy and DB migrations via Job | ![CI](https://github.com/khalikov-ibragim/site_the_sales/actions/workflows/ci.yml/badge.svg) |
| [wordbook](https://github.com/khalikov-ibragim/wordbook) | EN↔RU PWA dictionary with offline mode, LibreTranslate, Helm chart, k3s CI/CD deploy | ![CI](https://github.com/khalikov-ibragim/wordbook/actions/workflows/ci.yml/badge.svg) |
| [chat-messenger](https://github.com/khalikov-ibragim/chat-messenger) | Real-time chat: Socket.IO, Redis, PostgreSQL, horizontal scaling, k3s deploy | ![CI](https://github.com/khalikov-ibragim/chat-messenger/actions/workflows/ci.yml/badge.svg) |
| [file-gallery](https://github.com/khalikov-ibragim/file-gallery) | File storage/gallery: MinIO (S3), PostgreSQL, Helm chart, k3s CI/CD deploy | ![CI](https://github.com/khalikov-ibragim/file-gallery/actions/workflows/ci.yml/badge.svg) |

**Integration tests** are written in Python (`requests`) and cover not only health checks, but also business logic: CRUD, search, registration, duplicate handling, WebSocket message delivery, and file upload/deletion.

**Server automation** via Ansible: inventory → package installation → container startup → health check verification with the `uri` module. Playbooks are idempotent and tested on a RedOS virtual machine.

---

## 🚀 What I do

- **Kubernetes:** Deploy and manage apps in k3s with Deployments, Services, PVCs, ConfigMaps/Secrets, probes, HPA, and Helm charts
- **CI/CD:** End-to-end pipelines with linting, Helm validation, healthchecks, integration tests, image tagging by SHA, and automated deploy
- **Automation:** Ansible roles/playbooks for setup, bootstrapping, and monitoring
- **Observability:** Prometheus/Grafana/Alertmanager stack with Telegram alerts
- **Reliability:** Idempotent DB migrations via Kubernetes Jobs, readiness/liveness probes, rolling updates

---

## 🧭 Current Focus

- Strengthening Helm/k3s deployment practice in pet projects and commercial tasks
- Improving CI/CD reliability and deployment patterns
- Ansible roles and infrastructure automation
- Monitoring with Prometheus and Grafana

---

## 🔐 Information Security Reports

- [Security-Reports](https://github.com/khalikov-ibragim/Security-Reports) — OWASP Juice Shop: SQL injection (authentication bypass, union-based data extraction)
- [Security-Scripts](https://github.com/khalikov-ibragim/Security-Scripts) — PowerShell network host scanner and web path scanner

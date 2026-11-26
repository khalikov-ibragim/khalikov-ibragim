# Hi, I'm Ibragim 👋

System Administrator transitioning into DevOps. I build and automate self-hosted infrastructure: from containerization and CI/CD to Kubernetes deployments and observability.

## 🛠️ Tech Stack

- **Containers & Orchestration:** Docker, Podman, Docker Compose, Kubernetes (k3s), Helm
- **CI/CD:** GitHub Actions (linting, tests, build, push, deploy), self-hosted runners, kubeconform
- **Infrastructure as Code / Automation:** Ansible, Bash, systemd
- **Monitoring:** Prometheus, Grafana, Alertmanager, node-exporter, Blackbox Exporter
- **Backend:** Node.js (Express), Python (FastAPI)
- **Databases & Storage:** PostgreSQL, Redis, MinIO (S3)
- **Networking:** Nginx, Traefik (k3s), Cloudflare Tunnel, TLS/PKI, DNS
- **OS:** Linux (RedOS, Rocky Linux, Debian/Ubuntu)

## 🚀 What I do

- **Kubernetes:** Deploy and manage apps in k3s with Deployments, Services, Ingress, PVCs, ConfigMaps/Secrets, probes, HPA, and Helm charts
- **CI/CD:** End-to-end pipelines with linting (hadolint, yamllint, shellcheck), Helm validation (`helm lint`, `kubeconform`), healthchecks, integration tests, image tagging by SHA, and automated deploy to k3s
- **Automation:** Ansible roles/playbooks for cluster setup, node bootstrapping, and monitoring
- **Observability:** Full monitoring stack with alerts to Telegram
- **Reliability:** Idempotent DB migrations via Kubernetes Jobs, readiness/liveness probes, rolling updates

## 📌 Featured Projects

| Project | Description | Stack |
|---------|-------------|-------|
| [site-the-sales](https://github.com/khalikov-ibragim/site-the-sales) | E-commerce store, migrated to k3s with GitHub Actions CI/CD and DB migrations via Job | FastAPI, PostgreSQL, Nginx, Kubernetes, GitHub Actions |
| [chat-messenger](https://github.com/khalikov-ibragim/chat-messenger) | Real-time chat with horizontal scaling via Redis pub/sub, deployed to k3s | Node.js, Socket.IO, Redis, PostgreSQL, Kubernetes |
| [wordbook](https://github.com/khalikov-ibragim/wordbook) | PWA EN↔RU dictionary with offline support, Helm chart and k3s CI/CD deploy | Node.js, PostgreSQL, LibreTranslate, Docker Compose, Helm, Kubernetes |
| [file-gallery](https://github.com/khalikov-ibragim/file-gallery) | S3-based file gallery with Helm chart and k3s CI/CD deploy | Node.js, MinIO, PostgreSQL, Docker Compose, Helm, Kubernetes |
| [My-Devops-Practice](https://github.com/khalikov-ibragim/My-Devops-Practice) | Infra automation: Ansible, monitoring (Prometheus/Grafana), scripts | Ansible, Docker/Podman, Prometheus, Grafana |

## 📫 Contact

- GitHub: [khalikov-ibragim](https://github.com/khalikov-ibragim)

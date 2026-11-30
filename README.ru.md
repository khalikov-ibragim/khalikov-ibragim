# Привет, я Ибрагим 👋

Системный администратор Linux, переходящий в DevOps. Строю и автоматизирую self-hosted инфраструктуру: CI/CD, контейнеры, Kubernetes, Ansible и Bash.

[English version](./README.md)

**Коммерческая DevOps-задача (октябрь 2026):** собрал Kubernetes Job, который проверяет доверие к TLS внутри контейнера с пользовательским набором CA-сертификатов, опубликовал образ и считал результат через `kubectl logs`. Детали по запросу — внутренняя инфраструктура здесь не раскрывается.

## 📬 Контакты

- Telegram: `@Gerund1243`
- GitHub: [khalikov-ibragim](https://github.com/khalikov-ibragim) — issues или личные сообщения
- Локация: Санкт-Петербург; открыт к удалённой работе и релокации

---

## 🧰 Стек

- **Linux:** RedOS, Debian, Rocky — systemd, LVM, права, пакеты, CLI
- **Контейнеры и оркестрация:** Docker, Docker Compose, Podman, Kubernetes (k3s), Helm
- **CI/CD:** GitHub Actions, self-hosted runners, линтеры (yamllint, shellcheck, hadolint), helm lint, kubeconform, сборка/пуш образов, деплой
- **Автоматизация / IaC:** Ansible (плейбуки и роли), Bash, systemd
- **Мониторинг:** Prometheus, Grafana, Alertmanager, node-exporter, Blackbox Exporter
- **Backend:** Node.js (Express), Python (FastAPI)
- **БД и хранилища:** PostgreSQL, Redis, MinIO (S3)
- **Сеть:** Nginx, Traefik (k3s), Cloudflare Tunnel, TLS/PKI, DNS, TCP/IP, iptables, tcpdump
- **Windows:** Active Directory, GPO, Kaspersky Endpoint Security

---

## 📦 Проекты

У проектов похожий пайплайн:
`push → lint → build → tests → publish to Docker Hub → deploy`.

| Проект | Описание | Статус |
|--------|----------|--------|
| [site_the_sales](https://github.com/khalikov-ibragim/site_the_sales) | Интернет-магазин: FastAPI, PostgreSQL, nginx, JWT; деплой в k3s и миграции через Job | ![CI](https://github.com/khalikov-ibragim/site_the_sales/actions/workflows/ci.yml/badge.svg) |
| [wordbook](https://github.com/khalikov-ibragim/wordbook) | PWA-словарь EN↔RU с офлайн-режимом, LibreTranslate, Helm-чарт и деплой в k3s | ![CI](https://github.com/khalikov-ibragim/wordbook/actions/workflows/ci.yml/badge.svg) |
| [chat-messenger](https://github.com/khalikov-ibragim/chat-messenger) | Чат в реальном времени: Socket.IO, Redis, PostgreSQL, масштабирование, деплой в k3s | ![CI](https://github.com/khalikov-ibragim/chat-messenger/actions/workflows/ci.yml/badge.svg) |
| [file-gallery](https://github.com/khalikov-ibragim/file-gallery) | Галерея файлов: MinIO (S3), PostgreSQL, Helm-чарт, деплой в k3s | ![CI](https://github.com/khalikov-ibragim/file-gallery/actions/workflows/ci.yml/badge.svg) |

**Интеграционные тесты** написаны на Python (`requests`) и проверяют не только healthcheck, но и бизнес-логику: CRUD, поиск, регистрацию, обработку дублей, доставку WebSocket-сообщений, загрузку/удаление файлов.

**Автоматизация серверов** через Ansible: inventory → установка пакетов → запуск контейнеров → проверка здоровья модулем `uri`. Плейбуки идемпотентны и проверены на виртуальной машине RedOS.

---

## 🚀 Что умею

- **Kubernetes:** деплой и поддержка приложений в k3s: Deployments, Services, PVC, ConfigMap/Secret, probes, HPA, Helm-чарты
- **CI/CD:** сквозные пайплайны с линтингом, валидацией Helm, healthcheck, интеграционными тестами, тегами образов по SHA и автоматическим деплоем
- **Автоматизация:** Ansible-роли и плейбуки для первичной настройки и мониторинга
- **Наблюдаемость:** Prometheus + Grafana + Alertmanager с алертами в Telegram
- **Надёжность:** идемпотентные миграции через Kubernetes Job, readiness/liveness probes, rolling updates

---

## 🧭 Фокус сейчас

- Укреплять практику Helm/k3s на учебных проектах и коммерческих задачах
- Повышать надёжность CI/CD и паттернов развёртывания
- Ansible-роли и автоматизация инфраструктуры
- Мониторинг на Prometheus и Grafana

---

## 🔐 Отчёты по безопасности

- [Security-Reports](https://github.com/khalikov-ibragim/Security-Reports) — OWASP Juice Shop: SQL-инъекции (обход аутентификации, извлечение данных через UNION)
- [Security-Scripts](https://github.com/khalikov-ibragim/Security-Scripts) — PowerShell-сканер активных хостов и сканер веб-путей

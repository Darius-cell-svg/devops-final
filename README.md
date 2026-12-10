# DevOps Final Project

Комплексный проект, демонстрирующий полный цикл DevOps: от написания кода до автоматизации развертывания и мониторинга.

## 🛠 Стек технологий
- **Backend:** Node.js (Express, prom-client)
- **Контейнеризация:** Docker, Docker Compose
- **Мониторинг:** Prometheus, Grafana
- **CI/CD:** GitHub Actions, GitHub Container Registry (GHCR)
- **Автоматизация:** Ansible

## 🚀 Часть 1: Приложение и Docker
Приложение имеет три маршрута:
- `GET /` — возвращает строку "DevOps Final Project"
- `GET /health` — возвращает JSON `{ "status": "ok" }`
- `GET /metrics` — отдаёт метрики в формате Prometheus

**Запуск стека:**
`docker compose up -d --build`

Приложение доступно на порту `3000`, Prometheus — `9090`, Grafana — `3001`.

### 📸 Скриншоты Части 1
![Маршруты и метрики](docs/screenshots/01-app-routes.png)
![Prometheus UP](docs/screenshots/02-prometheus-up.png)
![Grafana Data Source](docs/screenshots/03-grafana-datasource.png)

## 🔄 Часть 2: CI/CD Pipeline
Настроен пайплайн в GitHub Actions (`.github/workflows/ci-cd.yml`), состоящий из трех job'ов:
1. **lint** — проверка кода (запускается на push и pull_request).
2. **test** — запуск тестов с сервисным контейнером Postgres (зависит от lint).
3. **build-and-push** — сборка и публикация образа в GHCR (запускается только при push в `main`).

Настроен Branch Protection для `main` (требуется PR и успешные проверки lint/test).

### 📸 Скриншоты Части 2
![GitHub Actions](docs/screenshots/04-actions-3jobs.png)
![GHCR Packages](docs/screenshots/05-ghcr-tags.png)
![PR Checks Passed](docs/screenshots/06-pr-checks.png)
![Branch Protection](docs/screenshots/07-branch-protection.png)

## ⚙️ Часть 3: Ansible
Написан плейбук `ansible/deploy.yml`, который:
- Проверяет и устанавливает Docker.
- Создает директорию `/opt/devops-final`.
- Копирует туда `docker-compose.yml` и `prometheus.yml`.
- Запускает стек через `docker compose up -d`.

Плейбук идемпотентен: повторный запуск не вносит изменений (`changed=0`).

### 📸 Скриншоты Части 3
![Ansible First Run](docs/screenshots/08-ansible-first-run.png)
![Ansible Second Run](docs/screenshots/09-ansible-idempotent.png)

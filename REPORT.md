# LifeDays: Jenkins CI/CD

## Мета
Налаштувати Jenkins controller/dispatcher, окремого агента та deployment server для автоматичної перевірки, пакування й розгортання проєкту.

## Структура
- `Jenkinsfile` — pipeline: checkout → dependencies → tests → package → deploy → smoke test.
- `docker-compose.yml` — Jenkins controller, inbound agent і deployment server.
- `Dockerfile` — образ deployment server.
- `tests/` — автоматичні тести.

## Запуск
```bash
docker compose up -d --build
```
Jenkins: `http://localhost:8080`, deployment server: `http://localhost:8000`.

Після першого запуску отримати пароль:
```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

У Jenkins встановити Pipeline, Git, SSH Agent і JUnit. Додати SSH credential з ID `deploy-ssh`, створити Pipeline from SCM та вказати GitHub URL. Для production deployment змінити `DEPLOY_HOST` у `Jenkinsfile` на адресу deployment server.

## Результат
Pipeline запускає тести, формує `dist/lifedays.tar.gz`, зберігає артефакт і виконує smoke test. Скриншоти запуску Docker, Jenkins job і успішного build додаються до цього файлу після виконання в середовищі користувача.

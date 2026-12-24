# Инструкция по подключению Golang-репозитория к SonarQube

## Цель документа

Данный документ описывает порядок интеграции репозитория с исходным кодом на языке **Go (Golang)** в платформу статического анализа кода **SonarQube** через конвейер **GitLab CI/CD**. Инструкция предназначена для разработчиков и DevOps-инженеров команды и позволяет автоматически контролировать качество кода, находить уязвимости, баги и «запахи кода» (code smells), а также блокировать сборку приложения при несоответствии правилам **Quality Gate**.

---

## Пошаговая инструкция

### Шаг 1. Создание проекта и генерация токена в SonarQube
1. Авторизуйтесь в веб-интерфейсе SonarQube (`https://sonarqube.176.108.242.9.nip.io`).
2. Нажмите **Create Project** -> **Manually**.
3. Укажите имя и уникальный ключ проекта (например, `my-golang-service`) и нажмите **Set Up**.
4. В разделе настройки анализа выберите **With GitLab CI** -> **Other (for JS, TS, Go, Python, PHP, ...)**.
5. В блоке генерации токена введите имя токена (например, `gitlab-ci-golang`), выберите срок действия и нажмите **Generate**.
6. Скопируйте полученный токен (`sqp_...`).

### Шаг 2. Настройка переменных окружения в GitLab
1. Откройте ваш репозиторий на GitLab и перейдите в **Settings -> CI/CD -> Variables**.
2. Создайте две переменные (снимите флаг **Protect variable**, чтобы проверки запускались в feature-ветках):
   - **`SONAR_HOST_URL`** — базовый адрес сервера SonarQube (`https://sonarqube.176.108.242.9.nip.io`).
   - **`SONAR_TOKEN`** — сгенерированный на Шаге 1 токен доступа (рекомендуется включить флаг **Mask variable**).

### Шаг 3. Добавление конфигурации сканера в корень репозитория
Создайте в корне вашего Golang-репозитория файл `sonar-project.properties` со следующим содержимым:

```properties
sonar.projectKey=my-golang-service
sonar.sources=.
sonar.exclusions=**/*_test.go,**/vendor/**
sonar.tests=.
sonar.test.inclusions=**/*_test.go
sonar.go.coverage.reportPaths=coverage.out
sonar.qualitygate.wait=true
```

### Шаг 4. Настройка пайплайна в `.gitlab-ci.yml`
Добавьте этап статического анализа `sonarqube_check` на стадию `test` (перед сборкой Docker-образа), предварительно сформировав отчёт покрытия тестами `coverage.out`:

```yaml
stages:
  - test
  - build

golang_test_and_sonar:
  stage: test
  image: golang:1.22-alpine
  script:
    - go test -coverprofile=coverage.out ./...
  artifacts:
    paths:
      - coverage.out
    expire_in: 1 hour

sonarqube_check:
  stage: test
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: [""]
  needs:
    - golang_test_and_sonar
  variables:
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"
    GIT_DEPTH: "0"
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - sonar-scanner -Dsonar.host.url="${SONAR_HOST_URL}" -Dsonar.token="${SONAR_TOKEN}"
```

### Шаг 5. Проверка работы и контроль Quality Gate
1. Закоммитьте файлы `sonar-project.properties` и `.gitlab-ci.yml` в вашу рабочую ветку и отправьте изменения в GitLab (`git push`).
2. Перейдите в раздел **Build -> Pipelines** в GitLab и убедитесь, что джоба `sonarqube_check` завершилась со статусом **Passed**.
3. Откройте дашборд вашего проекта в SonarQube — там отобразятся метрики покрытия кода тестами, найденные уязвимости, дублирование и итоговый статус **Quality Gate**.

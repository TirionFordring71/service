
## Выполнение Задания 7: Статический анализ кода в SonarQube и контроль Quality Gate

1. **Интеграция SonarQube в GitLab CI/CD (`.gitlab-ci.yml` и `sonar-project.properties`):**
   * В стадию `test` добавлена джоба **`sonarqube_check`** на базе официального образа `sonarsource/sonar-scanner-cli:latest`, которая запускает сканер с передачей параметров доступа через защищённые переменные GitLab CI/CD (`SONAR_HOST_URL` и `SONAR_TOKEN`).
   * В корне репозитория создан конфигурационный файл **`sonar-project.properties`** (`sonar.projectKey=service`, исключения для тестов, кэша и документации, а также параметр `sonar.qualitygate.wait=true`).
   * Стадия сборки образа **`build_image`** зависит от успешного завершения обеих проверок (`needs: [run_tests, sonarqube_check]`), что автоматически блокирует сборку и публикацию релиза при непройденном **Quality Gate**.

2. **Документация для разработчиков (`docs/sonarqube-golang-guide.md`):**
   * Подготовлено руководство по подключению репозиториев на языке **Go (Golang)** к платформе SonarQube через GitLab CI/CD, включающее разделы *«Цель документа»* и *«Пошаговая инструкция»* (создание проекта и токена, настройка переменных GitLab, конфигурация `sonar-project.properties` и пример пайплайна с выгрузкой покрытия тестами `coverage.out`).

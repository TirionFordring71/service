# syntax=docker/dockerfile:1
# Stage 1: Сборка и кэширование зависимостей (wheels)
FROM python:3.11-slim AS builder

WORKDIR /app

COPY requirements.txt .

# Кэшируем скачанные пакеты pip между сборками через BuildKit cache mount
RUN --mount=type=cache,target=/root/.cache/pip \
    pip wheel --wheel-dir /app/wheels -r requirements.txt

# Stage 2: Финальный легковесный образ приложения
FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /app/wheels /wheels
COPY requirements.txt .

# Устанавливаем зависимости из локальных wheels без повторного обращения к сети
RUN pip install --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels

# Копируем исходный код приложения (изменение кода не сбрасывает кэш слоёв зависимостей)
COPY . .

EXPOSE 8888

CMD ["python", "blog.py"]

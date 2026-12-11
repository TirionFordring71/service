# Stage 1: Сборка и кэширование зависимостей (wheels)
FROM python:3.11-slim AS builder

WORKDIR /app

COPY requirements.txt .

# Слой кэшируется Docker'ом до тех пор, пока не изменится requirements.txt
RUN pip wheel --wheel-dir /app/wheels -r requirements.txt

# Stage 2: Финальный легковесный образ приложения
FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /app/wheels /wheels
COPY requirements.txt .

# Устанавливаем зависимости из локальных wheels
RUN pip install --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels

# Копируем исходный код приложения (изменение кода не сбрасывает кэш зависимостей)
COPY . .

EXPOSE 8888

CMD ["python", "blog.py"]

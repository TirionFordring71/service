# Stage 1: Сборочный контейнер (Компиляция и выкачка зависимостей)
FROM python:3.11-alpine AS builder

WORKDIR /app

# Устанавливаем системные зависимости для сборки (если потребуются C-библиотеки)
RUN apk add --no-cache gcc musl-dev libffi-dev

# Включаем кэширование pip-зависимостей, о котором мы договаривались
ENV PIP_CACHE_DIR=/root/.cache/pip

COPY requirements.txt .

# Выкачиваем колеса (wheels) в изолированную директорию
RUN --mount=type=cache,target=/root/.cache/pip \
    pip wheel --no-cache-dir --no-deps --wheel-dir /app/wheels -r requirements.txt

# Stage 2: Финальный ультралегкий продакшн-образ
FROM python:3.11-alpine

WORKDIR /app

# Копируем скомпилированные зависимости из Stage 1
COPY --from=builder /app/wheels /images/wheels
COPY --from=builder /app/requirements.txt .

# Устанавливаем пакеты локально без обращения к внешней сети
RUN pip install --no-cache-dir --no-index --find-links=/images/wheels -r requirements.txt \
    && rm -rf /images

# Переносим исходный код Tornado-приложения
COPY . .

# Открываем порт приложения (по умолчанию для Tornado)
EXPOSE 8888

# Запуск приложения (меняем main.py на правильный blog.py)
CMD ["python", "blog.py"]


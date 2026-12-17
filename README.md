# Hello, World! на Flask

Запусти Docker Desktop для Apple Silicon і відкрий термінал у папці проєкту.
На Mac з M2 Docker автоматично вибере ARM64-версію образу Python 3.12.

## Створення образу

```sh
docker build -t flask-hello .
```

## Запуск контейнера

```sh
docker run --rm -p 5000:5000 flask-hello
```

Відкрий [http://localhost:5000](http://localhost:5000). На сторінці з’явиться **Hello, World!**
Щоб зупинити контейнер, натисни Ctrl+C у терміналі.

Якщо порт 5000 зайнятий, вимкни «Приймач AirPlay» у налаштуваннях macOS і повтори запуск.

## Розгортання на Render

1. Завантаж проєкт на GitHub. Залиш `render.yaml` і `Dockerfile` у корені репозиторію.
2. У [Render Dashboard](https://dashboard.render.com/) вибери **New → Blueprint**.
3. Підключи GitHub, вибери репозиторій і гілку `main`. Введи назву Blueprint.
4. Перевір, що для Web Service вибрано **Free**, і натисни **Deploy Blueprint**.
5. Дочекайся статусу **Live** і відкрий адресу сервісу з доменом `onrender.com`. Очікувана відповідь: **Hello, World!**

Render збирає образ із GitHub без Docker Hub. Gunicorn слухає `0.0.0.0` на порту зі змінної `PORT` (локально за замовчуванням — `5000`).
Після 15 хвилин без запитів [безкоштовний сервіс](https://render.com/docs/free) засинає. Наступне відкриття може зайняти близько хвилини.

## Публікація на Docker Hub

Створи на Docker Hub репозиторій `flask-hello`. Заміни `your_username` на свій логін:

```sh
docker login
docker tag flask-hello your_username/flask-hello:latest
docker push your_username/flask-hello:latest
```

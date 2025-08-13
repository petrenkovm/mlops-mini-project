# 🛠️ MLOps Mini Project: Titanic Survival Prediction

## 📌 Описание

Проект демонстрирует полный MLOps-пайплайн: от загрузки данных до деплоя модели в облако. Используется датасет Titanic для предсказания выживания пассажиров. Основной фокус — воспроизводимость, структурированность и облачная интеграция.

---

## 🚀 Стек технологий

- **Python**, **pandas**, **scikit-learn**
- **MLflow** — логирование экспериментов
- **Docker** — контейнеризация
- **AWS S3** — хранение артефактов
- **AWS CLI** — взаимодействие с облаком
- *(опционально)* **AWS Lambda** — инференс

---

## 📂 Структура проекта

```plaintext
mlops-mini/
├── data/
│   └── raw/
│       └── titanic.csv
├── mlartifacts/
│   └── model/
│       └── model.pkl
├── src/
│   ├── train_model.py
│   ├── upload_model_to_s3.py
│   └── utils.py
├── lambda_infer/
│   ├── lambda_function.py
│   ├── event.json
│   ├── requirements.txt
├── lambda_layer/
│   └── python/
├── docker/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── entrypoint.sh
├── docs/
│   └── setup_guide.md
├── screenshots/
│   ├── mlflow_ui.png
│   ├── s3_model.png
│   └── docker_build.png
├── .gitignore
├── .env.example
├── Makefile
└── README.md
📊 Этапы реализации
📥 Загрузка данных в S3

🧠 Обучение модели с логированием в MLflow

📦 Сохранение модели и загрузка в S3

🐳 Контейнеризация через Docker

☁️ Интеграция с AWS Lambda (опционально)

📸 Скриншоты


MLflow UI

S3 Bucket

Docker-сборка

📈 Результаты
Модель обучена и протестирована

Все этапы задокументированы

Проект готов к демонстрации и масштабированию

🧩 Возможные улучшения
Подключение SageMaker

CI/CD через GitHub Actions

Автоматизация деплоя через Terraform

👨‍💻 Автор
Виталий — технический лидер и практик MLOps

📚 Подробная инструкция по запуску: [docs/setup_guide.md](docs/setup_guide.md)


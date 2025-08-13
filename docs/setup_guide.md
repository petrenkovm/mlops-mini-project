# ⚙️ Руководство по запуску проекта

## 1. �� Установка зависимостей

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

2. ☁️ Настройка AWS
🔹 AWS CLI
aws configure

Укажи:

AWS Access Key ID

AWS Secret Access Key

Region: eu-central-1

🔹 .env файл
AWS_REGION=eu-central-1
AWS_PROFILE=default
S3_BUCKET=mlops-vitalii-2025-1970
S3_DATA_PREFIX=datasets/titanic/
MLFLOW_TRACKING_URI=http://host.docker.internal:5000

3. 📥 Загрузка данных в S3
aws s3 cp data/raw/titanic.csv s3://mlops-vitalii-2025-1970/datasets/titanic/titanic.csv

4. 🧠 Запуск обучения модели
python src/train_model.py

Модель сохраняется в mlartifacts/model/model.pkl Метрики логируются в MLflow

5. 📊 Запуск MLflow UI
mlflow ui

6. 🐳 Сборка и запуск контейнера
make build
make run

7. ☁️ Загрузка модели в S3
python src/upload_model_to_s3.py

8. 🧪 (Опционально) Интеграция с AWS Lambda
Подготовлен lambda_function.py
Упакован в lambda_package.zip
Возможна загрузка через S3 или Layer



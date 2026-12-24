FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080

# Tek worker (SECRET_KEY açılışta üretiliyor) + thread: tarayıcının boşta açtığı bağlantılar lab'ı kilitlemesin.
CMD ["gunicorn", "-b", "0.0.0.0:8080", "--threads", "8", "app:app"]

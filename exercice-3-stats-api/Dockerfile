FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .

FROM python:3.12-alpine AS runtime
WORKDIR /app
COPY app.py .
RUN pip install --no-cache-dir flask==3.0.0 numpy==1.26.0
EXPOSE 5000
CMD ["python", "app.py"]
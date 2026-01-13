FROM python:3.11-slim

WORKDIR /app

# Evita arquivos .pyc e buffer
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Dependências do sistema (caso precise de psycopg2 depois)
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copia dependências
COPY requirements.txt .

# Instala dependências Python
RUN pip install --no-cache-dir -r requirements.txt

# Copia o código
COPY . .

EXPOSE 8080

# Ajuste o app:app se necessário
CMD ["gunicorn", "-b", "0.0.0.0:8080", "app:app"]

FROM python:3.10-slim

WORKDIR /app

# Installer les dépendances Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copier tout le code source
COPY . .

# Python peut importer depuis /app
ENV PYTHONPATH=/app

EXPOSE 8501

CMD ["streamlit", "run", "Accueil.py", "--server.address=0.0.0.0", "--server.port=8501"]

# 🏨 Hôtel Management System

Application web de gestion hôtelière construite avec **Streamlit**, **MySQL** et **Docker**.

> Réalisé par : Sophia Yassfouli · Badr Eddaoudi · Marwa Aqrir · Zakaria Zaki · Ayoub Sabri · Asma Bennani — ENSA

---

## 📁 Structure du projet

```
hotel-management/
│
├── .env.example          ← modèle de configuration (copier → .env)
├── .gitignore
├── README.md
│
└── app/                  ← tout le code de l'application
    │
    ├── Accueil.py        ← page principale Streamlit
    ├── connect.py        ← connexion MySQL (lit les variables .env)
    ├── requirements.txt  ← dépendances Python
    ├── Dockerfile        ← image Docker pour Streamlit
    ├── compose.yaml      ← orchestre MySQL + phpMyAdmin + Streamlit
    │
    ├── pages/            ← pages secondaires (chargées auto par Streamlit)
    │   ├── Agencies.py
    │   ├── Chambers.py
    │   └── Reservation.py
    │
    ├── data/
    │   └── init.sql      ← script SQL exécuté au 1er démarrage MySQL
    │                       (crée les tables + insère les données)
    │
    └── assets/           ← images des chambres
        └── *.jpeg
```

---

## 🚀 Lancement avec Docker (recommandé)

### Prérequis
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé et démarré

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/ton-user/hotel-management.git
cd hotel-management

# 2. Créer votre fichier .env à partir du modèle
copy .env.example .env        # Windows
# cp .env.example .env        # Mac / Linux

# 3. Ouvrir .env et personnaliser les mots de passe si souhaité

# 4. Lancer tous les services
cd app
docker compose up --build

# 5. Accéder à l'application
#    🏨 Streamlit  → http://localhost:8501
#    🗃️ phpMyAdmin → http://localhost:8081
```

> La **base de données est créée automatiquement** au premier démarrage grâce à `data/init.sql`. Pas besoin d'écrire du SQL manuellement.

### Arrêter les services
```bash
docker compose down
# Pour supprimer aussi les données MySQL :
docker compose down -v
```

---

## 💻 Lancement local (sans Docker)

### Prérequis
- Python 3.10+
- MySQL installé et démarré localement

### Étapes

```bash
# 1. Installer les dépendances
pip install -r app/requirements.txt

# 2. Créer la base de données
#    Ouvrir MySQL et exécuter :
#    source app/data/init.sql

# 3. Définir les variables d'environnement
set DB_HOST=localhost
set DB_USER=root
set DB_PASS=votre_mot_de_passe
set DB_NAME=hotel
set DB_PORT=3306

# 4. Lancer Streamlit
cd app
streamlit run Accueil.py
```

---

## 🗄️ Comment fonctionne la base de données

```
data/init.sql
    │
    ▼ exécuté automatiquement par MySQL au 1er démarrage Docker
MySQL (conteneur "hotel_db")
    │
    ▼ connexion via SQLAlchemy
connect.py  →  engine MySQL
    │
    ▼ importé par toutes les pages
Accueil.py / Agencies.py / Chambers.py / Reservation.py
```

Le fichier `init.sql` contient :
- `CREATE TABLE` — structure de toutes les tables
- `INSERT INTO` — données initiales (villes, agences, chambres, réservations)

Vous n'avez **rien à faire manuellement** en SQL. Docker l'exécute tout seul.

---

## 🔒 Sécurité

- Ne jamais committer le fichier `.env` (il est dans `.gitignore`)
- Le fichier `.env.example` sert de documentation des variables nécessaires
- Changer les mots de passe par défaut avant tout déploiement en production

---

## 🛠️ Technologies

| Composant | Technologie |
|-----------|-------------|
| Frontend  | Streamlit   |
| Base de données | MySQL 8.0 |
| ORM       | SQLAlchemy  |
| Conteneurs | Docker Compose |
| Interface BDD | phpMyAdmin |

# Mostfa WARRAD — Portfolio & Mostfa AI

<p align="center">
  <strong>Portfolio professionnel et assistant de recrutement basé sur l'intelligence artificielle</strong>
</p>

<p align="center">
  <a href="https://mostfa915.github.io/">Portfolio en ligne</a> ·
  <a href="https://mostfa-ai-api.onrender.com/docs">API Documentation</a> ·
  <a href="https://github.com/mostfa915">GitHub</a>
</p>

---

## 1. Présentation du projet

Ce dépôt contient le portfolio professionnel de **Mostfa WARRAD**, ingénieur informatique orienté Full Stack, Cloud, DevOps et QA Automation, ainsi que **Mostfa AI Recruitment Assistant**.

Mostfa AI est un assistant conversationnel conçu pour présenter le profil professionnel, répondre aux questions des recruteurs et analyser l'adéquation entre les compétences documentées et une offre d'emploi.

L'assistant s'appuie sur un contexte de profil structuré et sur un modèle de langage accessible via l'API Groq.

### Objectifs

- Présenter le profil et les compétences professionnelles.
- Donner aux recruteurs un accès conversationnel aux informations du portfolio.
- Présenter les projets techniques.
- Analyser les offres d'emploi en identifiant les correspondances, les écarts et les exigences à confirmer.
- Maintenir une séparation entre interface web, backend et fournisseur d'intelligence artificielle.

## 2. Démonstration en ligne

| Composant | Adresse |
|---|---|
| Portfolio et interface chatbot | https://mostfa915.github.io/ |
| Backend API | https://mostfa-ai-api.onrender.com |
| Documentation Swagger | https://mostfa-ai-api.onrender.com/docs |
| Vérification de santé | https://mostfa-ai-api.onrender.com/health |

Le portfolio est hébergé sur GitHub Pages. Le backend FastAPI est déployé séparément sur Render.

## 3. Architecture

```mermaid
flowchart TD
    A[Recruiter / Visitor] --> B[GitHub Pages]
    B --> C[Chatbot interface]
    C -->|POST /api/chat| D[FastAPI on Render]
    D --> E[Profile context and validation]
    E --> F[Groq API]
    F --> E
    E --> D
    D --> C
    C --> A
```

### Flux de traitement

1. Le visiteur ouvre le portfolio.
2. Il pose une question dans l'interface Mostfa AI.
3. Le frontend transmet le message au backend via HTTPS.
4. FastAPI valide la requête.
5. Le backend transmet le contexte du profil et la question au modèle Groq.
6. La réponse générée est retournée au frontend et affichée dans le chatbot.

## 4. Technologies utilisées

### Frontend
- HTML5
- CSS3
- JavaScript
- Fetch API
- GitHub Pages

### Backend
- Python
- FastAPI
- Pydantic
- Uvicorn
- Python-dotenv

### Intelligence artificielle
- Groq API
- Modèle configuré : `openai/gpt-oss-20b`

### Hébergement et déploiement
- GitHub
- GitHub Pages
- Render

## 5. Structure du dépôt

```text
mostfa915.github.io/
│
├── index.html
├── README.md
├── .gitignore
│
└── backend/
    ├── main.py
    ├── requirements.txt
    ├── .env.example
    └── .env
```

- `index.html` : portfolio, interface utilisateur et logique JavaScript du chatbot.
- `backend/main.py` : application FastAPI, contexte du profil et intégration Groq.
- `backend/requirements.txt` : dépendances Python.
- `backend/.env` : variables d'environnement locales, non versionnées.
- `backend/.env.example` : exemple de configuration sans secret.

## 6. Fonctionnalités du backend

### Vérification de disponibilité

**GET `/health`**

Permet de vérifier que l'API répond.

Exemple de réponse :

```json
{
  "status": "ok",
  "service": "Mostfa AI"
}
```

### Conversation avec l'assistant

**POST `/api/chat`**

Accepte un message utilisateur et retourne la réponse générée par le modèle.

Requête :

```json
{
  "message": "Présente-moi le profil de Mostfa."
}
```

Réponse :

```json
{
  "answer": "Réponse générée par Mostfa AI..."
}
```

### Validation

Le schéma Pydantic `ChatRequest` impose :
- Un message obligatoire.
- Une longueur minimale de 1 caractère.
- Une longueur maximale de 5 000 caractères.

### Documentation interactive

La documentation OpenAPI est disponible sur :

https://mostfa-ai-api.onrender.com/docs

## 7. Installation et exécution locale

### Prérequis

- Python 3.12 recommandé.
- Git.
- Un compte Groq et une clé API valide.

### Étape 1 — Cloner le dépôt

```bash
git clone https://github.com/mostfa915/mostfa915.github.io.git
cd mostfa915.github.io
```

### Étape 2 — Créer l'environnement Python

Sous Windows PowerShell :

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Étape 3 — Installer les dépendances

```powershell
pip install -r requirements.txt
```

### Étape 4 — Configurer les variables d'environnement

Créer un fichier `backend/.env` :

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
```

Remplacer `your_groq_api_key` par une clé Groq personnelle.

Ne jamais publier ce fichier ou partager son contenu.

### Étape 5 — Démarrer le backend

Depuis le dossier `backend` :

```powershell
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

L'API locale sera accessible à l'adresse :

- API : http://127.0.0.1:8000
- Swagger : http://127.0.0.1:8000/docs
- Health : http://127.0.0.1:8000/health

## 8. Configuration et déploiement

### Frontend — GitHub Pages

Le frontend est publié depuis la branche `main` du dépôt GitHub.

Adresse publique :

https://mostfa915.github.io/

Le chatbot utilise l'URL publique du backend :

```javascript
const API_URL = "https://mostfa-ai-api.onrender.com/api/chat";
```

### Backend — Render

Configuration du service :

| Paramètre | Valeur |
|---|---|
| Service name | `mostfa-ai-api` |
| Runtime | Python 3 |
| Root directory | `backend` |
| Build command | `pip install -r requirements.txt` |
| Start command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |

Variables d'environnement à configurer dans Render :

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Clé privée d'accès à Groq |
| `GROQ_MODEL` | Identifiant du modèle Groq |

Les secrets doivent être configurés dans l'environnement du service Render et ne doivent jamais être enregistrés dans Git.

**Note :** l'instance gratuite Render peut se mettre en veille après une période d'inactivité. La première requête suivante peut donc être retardée.

## 9. Sécurité et bonnes pratiques

Le projet applique plusieurs précautions :

- Clé Groq conservée dans une variable d'environnement.
- Fichier `.env` exclu du suivi Git.
- Validation des messages entrants avec Pydantic.
- Origines CORS explicitement déclarées.
- Réponses d'erreur génériques pour les erreurs du fournisseur IA.
- Distinction entre les expériences professionnelles et les projets personnels dans le contexte de l'assistant.
- Instructions empêchant l'assistant d'inventer des compétences, certifications ou expériences.

### Points à renforcer avant une utilisation à grande échelle

- Ajouter une limitation du nombre de requêtes (rate limiting).
- Ajouter une protection contre les abus et les appels automatisés.
- Mettre en place une surveillance des erreurs et de la consommation API.
- Définir une politique de conservation des données et de confidentialité.
- Évaluer l'ajout d'une authentification si de futures fonctionnalités privées le nécessitent.

## 10. Limites connues

- Les réponses dépendent du contexte de profil fourni au modèle et peuvent nécessiter une vérification humaine.
- L'assistant ne remplace pas une décision de recrutement.
- La disponibilité dépend également du fournisseur Groq et de l'hébergement Render.
- Le service Render gratuit peut connaître des délais de redémarrage après une période d'inactivité.

## 11. Auteur et contact

**Mostfa WARRAD**  
Ingénieur informatique — Full Stack, Cloud, DevOps & QA Automation

- Portfolio : https://mostfa915.github.io/
- GitHub : https://github.com/mostfa915
- LinkedIn : https://www.linkedin.com/in/mostfa-warad
- Email : mostfa.wrad@gmail.com

---

<p align="center">
  <strong>Mostfa AI Recruitment Assistant</strong><br>
  Portfolio · Full Stack · Cloud · DevOps · QA Automation · AI
</p>

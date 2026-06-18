# Déploiement — Agent IA PMO

Ce repo assemble l'application complète (backend FastAPI + frontend React + Postgres)
via Docker Compose. Les deux applications sont incluses en **sous-modules git** :

| Sous-module | Repo |
|---|---|
| `backend_FastAPI/agent-ia-pmo` | https://github.com/Soultone-hub/agent-ai-pmo |
| `frontend-react` | https://github.com/Soultone-hub/ai-pmo-frontend |

---

## Hébergement gratuit recommandé : Oracle Cloud « Always Free »

L'app charge des modèles ML lourds (torch + spaCy `fr_core_news_lg` + embeddings),
soit ~4–5 Go de RAM. Les tiers gratuits classiques (Render 512 Mo, Fly.io 256 Mo)
sont insuffisants. **Oracle Cloud Always Free** offre une VM ARM gratuite à vie
(jusqu'à 24 Go de RAM / 4 cœurs) — largement suffisant.

### 1. Créer la VM

1. Compte sur https://www.oracle.com/cloud/free/ (carte bancaire demandée pour
   vérification, **non débitée** sur le tier Always Free).
2. Créer une instance **Compute** :
   - Image : **Ubuntu 22.04**
   - Forme : **VM.Standard.A1.Flex** (ARM Ampere — *Always Free eligible*)
   - 4 OCPU / 12–24 Go RAM (dans les limites gratuites)
3. Télécharger la clé SSH proposée.
4. Réseau : dans la **Security List** du sous-réseau, autoriser le trafic entrant
   sur les ports **80** (HTTP) et **443** (HTTPS).

### 2. Se connecter et installer Docker

```bash
ssh -i ma-cle.key ubuntu@IP_PUBLIQUE_DE_LA_VM

curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker   # docker sans sudo
```

### 3. Récupérer le projet (une seule commande grâce aux sous-modules)

```bash
git clone --recurse-submodules https://github.com/Soultone-hub/agent-ia-pmo-deploy.git
cd agent-ia-pmo-deploy
```

### 4. Configurer les secrets

```bash
cp .env.production.example .env
nano .env        # remplir : mots de passe, GROQ_API_KEY, SECRET_KEY, SMTP, FRONTEND_URL
```

- `SECRET_KEY` : générer avec `openssl rand -hex 32`
- `FRONTEND_URL` : `http://IP_PUBLIQUE` (ou `https://ton-domaine.com` avec un domaine)

### 5. Lancer

```bash
docker compose up --build -d
docker compose logs -f          # suivre le démarrage (le 1er build est long)
```

Accès : `http://IP_PUBLIQUE_DE_LA_VM`

---

## Mettre à jour l'app plus tard

```bash
# sur le VPS
git submodule update --remote --merge   # récupère les derniers commits des 2 apps
docker compose up --build -d
```

---

## Sécurité (à faire avant la mise en ligne réelle)

- **HTTPS** : ajouter un domaine + reverse-proxy Caddy/Traefik (certificat SSL auto).
  Indispensable : cookies `httpOnly` d'auth + données personnelles (RGPD).
- **Fermer le port 5432** : retirer le mapping `ports: "5432:5432"` du service `db`
  dans `docker-compose.yml` (Postgres n'a pas besoin d'être exposé sur internet).
- Ne jamais commiter le fichier `.env` (déjà protégé par `.gitignore`).

# Interface IA Unifiée

Une application Next.js qui intègre l'API Google Gemini avec les services Google Cloud pour créer une interface de contrôle unifiée.

## Fonctionnalités

### 🤖 Intelligence Artificielle
- Intégration avec l'API Gemini via ZAI Web Dev SDK
- Compréhension en langage naturel des commandes
- Orchestration intelligente des actions

### 📁 Gestion des Fichiers Locaux
- Lister les fichiers et dossiers
- Lire le contenu des fichiers
- Créer des dossiers
- Écrire et supprimer des fichiers
- Navigation sécurisée dans les répertoires

### ☁️ Google Cloud Storage
- Lister les buckets et les fichiers
- Uploader des fichiers vers GCS
- Télécharger des fichiers depuis GCS
- Supprimer des fichiers dans GCS
- Créer de nouveaux buckets

## Architecture

### Frontend (Next.js 15 + TypeScript)
- Interface de chat moderne avec shadcn/ui
- Gestion en temps réel des conversations
- Affichage structuré des réponses (fichiers, erreurs, succès)

### Backend (API Routes)
- `/api/chat` - Point d'entrée principal pour l'IA
- `/api/gcs` - Opérations Google Cloud Storage
- `/api/set-context` - Gestion du contexte de travail

### Sécurité
- Validation des chemins de fichiers
- Restrictions d'accès aux répertoires autorisés
- Pas d'exécution de code généré dynamiquement
- Gestion sécurisée des credentials

## Installation

1. Cloner le projet
2. Installer les dépendances :
   ```bash
   npm install
   ```

3. Configurer les variables d'environnement (optionnel) :
   ```bash
   cp .env.local.example .env.local
   ```

4. Démarrer le serveur de développement :
   ```bash
   npm run dev
   ```

## Configuration Google Cloud

Pour utiliser les fonctionnalités Google Cloud Storage :

1. Créer un projet Google Cloud Platform
2. Activer l'API Cloud Storage
3. Créer un compte de service avec les permissions appropriées
4. Télécharger le fichier de clé JSON
5. Configurer la variable d'environnement :
   ```
   GOOGLE_APPLICATION_CREDENTIALS="./path/to/service-account-key.json"
   ```

## Utilisation

### Commandes de fichiers locaux
- "Liste les fichiers" - Affiche les fichiers du dossier actuel
- "Crée un dossier test" - Crée un nouveau dossier
- "Lire fichier.txt" - Affiche le contenu d'un fichier
- "Écris 'Bonjour' dans hello.txt" - Crée un fichier avec du contenu
- "Supprime fichier.txt" - Supprime un fichier

### Commandes Google Cloud
- "Liste mes buckets GCS" - Affiche tous vos buckets
- "Liste les fichiers du bucket mon-bucket" - Affiche les fichiers d'un bucket
- "Upload fichier.txt vers mon-bucket" - Upload un fichier vers GCS
- "Télécharge fichier.txt depuis mon-bucket vers /tmp/" - Télécharge un fichier
- "Crée un bucket nouveau-bucket" - Crée un nouveau bucket

## Technologies Utilisées

- **Framework**: Next.js 15 avec App Router
- **Langage**: TypeScript 5
- **UI**: shadcn/ui + Tailwind CSS 4
- **IA**: ZAI Web Dev SDK (Gemini API)
- **Cloud**: Google Cloud Storage SDK
- **Développement**: npm, nodemon

## Structure du Projet

```
src/
├── app/
│   ├── api/
│   │   ├── chat/          # API principale pour l'IA
│   │   ├── gcs/           # API Google Cloud Storage
│   │   └── set-context/   # Gestion du contexte
│   └── page.tsx           # Interface principale
├── components/ui/         # Composants shadcn/ui
└── lib/
    └── gcs-service.ts     # Service Google Cloud Storage
```

## Sécurité

- Validation stricte des chemins de fichiers
- Restrictions aux répertoires autorisés
- Pas d'exécution de code généré par l'IA
- Utilisation de prompts structurés pour éviter les injections
- Gestion sécurisée des credentials cloud

## Développement

- Le serveur de développement se relance automatiquement lors des changements
- Les logs sont disponibles dans `dev.log`
- Utiliser `npm run lint` pour vérifier la qualité du code

## Prochaines Évolutions

- Support de plus de services Google Cloud (Compute Engine, BigQuery, etc.)
- Interface graphique pour l'exploration de fichiers
- Gestion des permissions utilisateur
- Historique des commandes
- Export/import de configurations
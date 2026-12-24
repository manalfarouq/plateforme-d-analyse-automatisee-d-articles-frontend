# Analyse automatisée d'articles : frontend

Interface web où l'on colle un article pour obtenir sa catégorie, un résumé d'une phrase et son ton.

Elle a besoin du [backend FastAPI](https://github.com/manalfarouq/Plateforme-d-analyse-automatisee-d-articles-backend), qui appelle Hugging Face et Gemini.

## Fonctionnalités

- Création de compte et connexion ; le jeton JWT est gardé dans `localStorage`.
- Page d'analyse réservée aux personnes connectées (`ProtectedRoute`).
- Affichage de la catégorie, de son score, du résumé et du ton, avec états de chargement et d'erreur.
- Historique des analyses.

Construit avec Next.js 16 (App Router), React 19, CSS Modules et Tailwind CSS 4.

## Démarrage

Prérequis : Node.js 20 et le backend lancé sur les ports 8000 (comptes) et 8001 (analyse).

```bash
git clone https://github.com/manalfarouq/plateforme-d-analyse-automatisee-d-articles-frontend.git
cd plateforme-d-analyse-automatisee-d-articles-frontend
npm install
npm run dev
```

L'application s'ouvre sur `http://localhost:3000`. Les adresses du backend sont réglées dans [next.config.ts](next.config.ts), qui relaie `/api/auth` et `/api/analyse`.

## Structure

| Dossier | Contenu |
|---|---|
| `app/auth` | connexion et inscription |
| `app/analyse` | page d'analyse |
| `app/services/api.js` | appels au backend |
| `components` | en-tête, animations, protection des pages |

## Limites

- Les adresses du backend visent la machine locale : dans un conteneur Docker, elles sont à adapter dans `next.config.ts`.
- Un jeton dans `localStorage` est lisible par tout script de la page ; un cookie `HttpOnly` serait plus sûr.
- Pas de tests automatisés.

# MyCV

Application web de gestion de CV:
- upload d'un CV existant
- detection automatique des sections avec Google AI (Gemini)
- fallback quand quota IA depasse (429)
- edition manuelle + amelioration automatique
- authentification locale
- historique de versions du CV
- export JSON / Word (.doc) / PDF (impression navigateur)

## Prerequis

- Node.js 18+ (fetch natif)

## Installation

Ce projet est volontairement sans dependances externes.

1. Verifie le fichier `.env`:

```env
GOOGLE_AI_API_KEY=...
GOOGLE_AI_MODEL=gemini-2.0-flash
PORT=3000
```

2. Lance l'application:

```bash
npm start
```

3. Ouvre:

`http://127.0.0.1:3000`

## API interne

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `POST /api/cv/analyze`
  - body JSON:
    - `fileName`
    - `mimeType`
    - `base64Data`
    - `language` (optionnel, par defaut `fr`)
- `POST /api/cv/improve`
  - body JSON:
    - `cvData`
    - `focus` (optionnel)
- `PUT /api/cv/save`
  - body JSON:
    - `cvData`
    - `note` (optionnel)
- `GET /api/cv/history`
- `GET /api/cv/history/:id`

## Notes

- La cle API est lue depuis `.env` (jamais depuis le frontend).
- Le fichier edite est ecrit en local dans `cv-last-edit.json`.
- Les utilisateurs et l'historique sont stockes dans `data/users.json` et `data/cv-history.json`.

## Erreur quota Google AI (429)

Si tu vois `You exceeded your current quota`:
1. Ouvre Google AI Studio et verifie le projet associe a la cle API.
2. Active la facturation (billing) ou augmente le quota.
3. Verifie les rate limits sur le modele choisi.
4. Relance ensuite l'analyse.

En attendant, l'app passe en mode fallback pour ne pas bloquer l'edition.

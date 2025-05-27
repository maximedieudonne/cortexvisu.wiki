#  Mode développement (dev)

Utilise dev.bat (ou launch_app.py) pour lancer automatiquement :

    - npm run dev → front (port 5173)

    - uvicorn tools.api:app --reload → back (port 8000)

Tu développes ainsi en hot reload avec :

    - CSS et JS qui se rechargent automatiquement

    - Backend Python qui se met à jour à chaque sauvegarde

# Mode Production (build)

```bash
npm run build       # génère le frontend dans /dist
python launch_app.py  # compile + sert le frontend + API sur localhost:8000
```
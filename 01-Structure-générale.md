# Structure générale

L'application repose sur deux parties complémentaires :

```arduino
cortexvisu/
├── frontend/ (Three.js + Vite)
├── backend/  (FastAPI + Python)
└── public/   (textures/meshes temporaires + histo + colorbar)
```
Elle est entièrement locale (aucun envoi externe) et fonctionne via le navigateur.
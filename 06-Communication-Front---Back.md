Les appels entre le frontend et le backend se font via des requêtes HTTP (POST ou GET) :


| Endpoint               | Action                                               |
|------------------------|------------------------------------------------------|
| `POST /api/upload-mesh`     | Envoie un fichier `.gii` de surface                 |
| `POST /api/upload-texture`  | Envoie une texture scalaire                        |
| `POST /api/compute-curvature` | Calcule la courbure (Python) et renvoie les scalaires |
| `GET /api/ping`             | Test de santé de l’API                             |


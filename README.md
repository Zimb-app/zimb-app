# zimb.app : quoi de neuf depuis votre dernière visite

Site : https://zimb.app

Une seule page statique (`index.html`, sans dépendance) qui lit l'index commun
https://api.zimb.app/v1/index.json puis, pour chaque catégorie, son fichier de nouveautés :

| Catégorie | Source |
|---|---|
| Streaming, Jeux, Ciné | `https://<site>/api/v1/nouveautes.json` : arrivées des 7 derniers jours, avec `ajoute_le` |
| Actus | `api_v1_catalogue` (Supabase) : les 50 dernières histoires, filtrées sur `details.premiere_vue` |

La date de la dernière visite est gardée dans le navigateur (`localStorage`, clé `zimb-visite`) ; elle reste
la même pendant toute la session (`sessionStorage`), pour qu'un rechargement ne fasse pas disparaître les
nouveautés. Première visite : les nouveautés de la semaine. « Tout marquer comme vu » remet le compteur à zéro.

Aucune donnée n'est envoyée nulle part : tout se passe dans le navigateur.

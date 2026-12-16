---
Partie 1 - Sécurité des données
---
| Service  | Composant de Pignada                                  | Adresse sur le poste                                              | Volume                    |
|----------|--------------------------------------------------------|---------------------------------------------------------------------|----------------------------|
| proxy    | Frontal de l'application web et API                    | `http://127.0.0.1:8080` (HTTP)<br>`https://127.0.0.1:8443` (HTTPS) | Aucun                      |
| api      | Application web et API de suivi                        | Joignable uniquement à travers le proxy                            | Aucun                      |
| db       | Base de données managée                                 | Joignable uniquement depuis les autres conteneurs                  | `pignada_db-donnees`       |
| stockage | Stockage objet, compartiment `pignada-preuves`          | `http://127.0.0.1:8333`                                            | `pignada_stockage-donnees` |

Exercice 2 - -
Faille D -
Analyser

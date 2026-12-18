---
Partie 1 - Sécurité des données
---
| Service  | Composant de Pignada                                  | Adresse sur le poste                                              | Volume                    |
|----------|--------------------------------------------------------|---------------------------------------------------------------------|----------------------------|
| proxy    | Frontal de l'application web et API                    | `http://127.0.0.1:8080` (HTTP)<br>`https://127.0.0.1:8443` (HTTPS) | Aucun                      |
| api      | Application web et API de suivi                        | Joignable uniquement à travers le proxy                            | Aucun                      |
| db       | Base de données managée                                 | Joignable uniquement depuis les autres conteneurs                  | `pignada_db-donnees`       |
| stockage | Stockage objet, compartiment `pignada-preuves`          | `http://127.0.0.1:8333`                                            | `pignada_stockage-donnees` |

Exercice 2
-

Faille D - Analyser

| Faille | Données exposées | Cause du support de cours | Menace de la séance précédente |
|--------|------------------|---------------------------|--------------------------------|
| A | Table `clients` (nom, téléphone, adresse, ville) et table `utilisateurs` (identifiant, empreinte du mot de passe, rôle, nom) | La saisie `numero` est insérée telle quelle dans la requête SQL au lieu d'une requête paramétrée. Le message d'erreur détaillé aide aussi l'attaquant. | Injection SQL |
| B | Contenu du compartiment `pignada-preuves` : bons de livraison en PDF contenant des données clients | Compartiment rendu public par une politique d'accès trop permissive, sans clé d'accès demandée (mauvaise configuration) | Fuite de données par accès non autorisé |
| C | Accès complet au compte `admin` et à tout ce qu'il peut faire | Mot de passe faible et prévisible, sans limitation des tentatives de connexion | Attaque par force brute ou par dictionnaire |
| D | Liste complète des clients via `/api/admin/clients` | Le serveur ne vérifie pas le rôle : un jeton de chauffeur suffit pour accéder à la route admin (contrôle d'accès défaillant) | Élévation de privilèges |

Mesures contre la faille C :

- Mots de passes robustes
- MFA
- Un mot de passe différent partout

Exercice 3
-

Pignada devrait avec le client s'échanger le mot de passe à l'aide de clé de chiffrement, en utilisant le chiffrement asymétrique car il permet une sécurité supplémentaire par rapport au chiffrement simple
L'envoyer dans le même courrier centralise tous les moyens de se connecter au compte donc il faut détacher ces 2 informations.

La vérification a échouée car la clé de chiffrement du premier fichier n'est pas le même que celui du fichier modifié.

La signature permet de prouver que le bon vient de Pignada car la clé privée est propre à Pignada. Si la clé s'avère volée cela créerait une usurpation d'identité et impacterait la confidentialité et l'intégrité

Exercice 4
-
Première commande : Méthode utilisée GET, code obtenu 404, correspond à une erreur qui indique que la page n'existe pas.

Deuxième commande : Méthode utilisée GET, code obtenu 401, correspond à un manque d'identifiants valides.

Troisième commande : Méthode utilisée POST, code obtenu 401, correspond à un manque d'identifiants valide.

La version de TLS qui a été négociéer est la version 1.3. La suite correspond au type de chiffrement, au type de hachage.

Curl refuse le certificat de Pignada sans l'option --cacert car le certificat de Piganada est signé en privé. Celui de cyber.gouv.fr a été signée publiquement.

La clé ca.key ne doit jamais rester sur le même serveur que les certificats qu'elle signe car en cas de compromission du serveur, l'attquant pourra distribuer de faux certificats que les autres verront comme authentiques.

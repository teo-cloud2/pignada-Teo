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

---
Partie 2 - Sécurité des applciations
---
Exercice 5
-
Analyse de l'image Docker `pignada-api:1.0` avec Trivy.

| Niveau de gravité | Système (Alpine 3.18.6) | Bibliothèques Python | Total |
|:----------------:|:----------------------:|:--------------------:|:-----:|
| CRITICAL         | 3                      | 0                    | 3     |
| HIGH             | 8                      | 3                    | 11    |
| MEDIUM           | 15                     | 6                    | 21    |
| LOW              | 12                     | 2                    | 14    |
| **TOTAL**        | **38**                 | **11**               | **49** |

L'avertissement "This OS version is no longer supported by the distribution" siginifie que la version de l'OS est en fin de support et si de nouvelles failles apparaissent elles ne seront pas mises à jour. Ca a donc un impact pour la sécurité de l'image.

Exercice 6
-
| CVE | Composant touché | Score CVSS NVD | Vecteur CVSS NVD | Version corrigée | Utilisé par l’API Pignada ? | Priorité retenue |
|---|---|---|---|---|---|---|
| CVE-2024-45491 | libexpat | 9,8 (CRITICAL) | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | 2.6.3-r0 | À vérifier. libexpat est présent dans l’image Docker, mais le rapport ne prouve pas que l’API l’utilise directement. | **P1 – Critique** : corriger en priorité. |
| CVE-2024-6119 | OpenSSL (libcrypto3, libssl3) | 7,5 (HIGH) | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | 3.1.7-r0 | À vérifier. OpenSSL est présent dans l’image. Il peut être utilisé indirectement pour les communications TLS et la vérification des certificats. | **P1 – Haute** : corriger rapidement, notamment si l’API effectue des vérifications de certificats. |
| CVE-2024-6345 | Python setuptools | 8,8 (HIGH) | `CVSS:3.0/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` | 70.0.0 | À vérifier. setuptools est installé dans l’environnement Python, mais son usage est souvent lié à l’installation et à la construction des paquets plutôt qu’au fonctionnement direct de l’API. | **P2 – Moyenne** : corriger, avec priorité accrue si l’API utilise les fonctions de téléchargement concernées avec des données non fiables. |

L'écart entre le niveau de gravité affiché par Trivy et le score de la CVSS de la NVD pour les vulnérabilités peut s'expliquer par le contexte de l'environnement utilisateur.

Une vulnérabilité au score élevée peut être moins prioritaire qu'une autre chez Pignada car cela dépend de la menace et des facteurs qui pourraient exploiter cette fzille;

Exercice 7
-

L’analyse initiale de l’image `pignada-api:1.0`, basée sur Alpine 3.18.6, détectait **49 vulnérabilités** :

- 3 vulnérabilités CRITICAL.
- 11 vulnérabilités HIGH.
- 21 vulnérabilités MEDIUM.
- 14 vulnérabilités LOW.

La présence de vulnérabilités critiques et élevées dans l’image de base et dans les bibliothèques Python justifiait une mise à jour prioritaire.
- 
Vulnérabilités les plus graves :

Le rapport Trivy fournit les niveaux de gravité, mais pas les scores CVSS numériques. Les vulnérabilités HIGH restantes après la première mise à jour sont les suivantes :

| Vulnérabilité | Composant | Gravité | Version corrigée | Risque principal |
|---|---|---|---|---|
| CVE-2026-119586 | sqlite-libs | HIGH | 3.54.1-r1 | Exécution arbitraire de commandes via la commande `.recover` de SQLite |
| CVE-2025-47273 | setuptools | HIGH | 78.1.1 | Path traversal dans `PackageIndex` |
| CVE-2026-124747 | busybox, busybox-binsh, ssl_client | HIGH | 1.38.0-r12 | Débordement de tampon dans `wget` lors d’une reprise FTP |

Les trois vulnérabilités CRITICAL présentes avant correction ont été supprimées par la mise à jour de l’image de base.
-
Vérification :

| Niveau de gravité | Avant correction<br>Alpine 3.18.6 | Après mise à jour<br>Alpine 3.25.1 | Après correctifs complémentaires<br>cible |
|---|---:|---:|---:|
| CRITICAL | 3 | 0 | 0 |
| HIGH | 11 | 5 | 0 |
| MEDIUM | 21 | 7 | 0 |
| LOW | 14 | 4 | 0 |
| **TOTAL** | **49** | **16** | **0** |

Répartition par composant :

| Composant | Avant | Après mise à jour | Réduction |
|---|---:|---:|---:|
| Système Alpine | 38 | 13 | -25 |
| Bibliothèques Python | 11 | 3 | -8 |
| **Total** | **49** | **16** | **-33** |

La mise à jour vers Alpine 3.25.1 a permis de supprimer :

- Les 3 vulnérabilités CRITICAL.
- 6 vulnérabilités HIGH sur 11.
- 14 vulnérabilités MEDIUM sur 21.
- 10 vulnérabilités LOW sur 14.

Le nombre total de vulnérabilités est passé de **49 à 16**, soit une réduction de **67,3 %**.
-
Vulnérabilités restantes :

Après la mise à jour vers Alpine 3.25.1, **16 résultats** restent détectés, correspondant à **8 vulnérabilités uniques**.

| Vulnérabilité | Composant | Gravité | Version corrigée | Décision |
|---|---|---|---|---|
| CVE-2026-119586 | sqlite-libs | HIGH | 3.54.1-r1 | Corriger en priorité |
| CVE-2025-47273 | setuptools | HIGH | 78.1.1 | Corriger rapidement |
| CVE-2026-124747 | busybox, busybox-binsh, ssl_client | HIGH | 1.38.0-r12 | Corriger via la mise à jour Alpine |
| CVE-2026-38753 | busybox, busybox-binsh, ssl_client | MEDIUM | 1.38.0-r10 | Corriger avec BusyBox 1.38.0-r13 |
| CVE-2026-38755 | busybox, busybox-binsh, ssl_client | MEDIUM | 1.38.0-r13 | Corriger avec BusyBox 1.38.0-r13 |
| CVE-2026-59890 | setuptools | MEDIUM | 83.0.0 | Corriger avec setuptools 84.1.0 |
| CVE-2025-60876 | busybox, busybox-binsh, ssl_client | LOW | 1.38.0-r11 | Corriger via la mise à jour Alpine |
| GHSA-xmj3-9gf7-h52w | setuptools | LOW | 84.1.0 | Corriger avec setuptools 84.1.0 |

Les 16 résultats sont supérieurs au nombre de vulnérabilités uniques, car les CVE de `busybox` sont comptées plusieurs fois : pour `busybox`, `busybox-binsh` et `ssl_client`.

Pour que l'image ne vieillisse plus sans que personne ne le remarque il faut mettre les image en latest et faire un script qui fasse les mises à jours automatiquement avec une tâche cron.

Exercice 8
-
Après la restauration les 2 livraisons témoins sont passées en livraison validées car elle ont récupérées leurs anciens statuts.

L'exercice permet de montrer que la fréquence des sauvegardes et le RPO est qu'en faisant des sauvegardes régulières, le RPO peut être respecté selon sa demande.

La règle 3-2-1 dit qu'il faut 3 jeux de données, 2 différentes et 1 en ligne. Il faudrait placer les copies dans un environnement isolé de sauvegarde à Pignada.

La sauvegarde est chiffrée pour qu'en cas de ransomware, celle ci ne soit pas modifiée. Si la phrase de passe est perdue, ce jeu de sauvegarde ne sera pas déchiffrable.

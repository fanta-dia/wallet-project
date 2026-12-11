# Journal du projet Wallet

## Pièges trouvés et corrigés
| # | Piège | Correction |
|---|---|---|
| 1 | bcrypt absent des dépendances : inscription en erreur 500 | ajouté à requirements.txt (bcrypt==4.0.1) |
| 2 | Solde initial libre à la création d'un compte | refusé si différent de 0 (400) |
| 3 | La devise est enregistrée mais jamais utilisée | seule la devise XOF est acceptée (400 sinon) |
| 4 | Taux d'intérêt de l'épargne jamais appliqué | route POST /accounts/{id}/interest (taux en %) |
| 5 | Suppression d'un compte avec historique : erreur 500 (clé étrangère) | refus si solde non nul, message clair sinon |
| 6 | Connexions à la base non fermées en cas d'erreur | try/finally sur les fonctions du dépôt |
| 7 | Deux serveurs sur la même base : "database is locked" | un seul serveur à la fois |

## Pièges identifiés, non corrigés
- created_at est fourni par l'utilisateur à l'inscription.
- wallet.db est créé dans le dossier de lancement (chemin relatif).
- Le jeton expire au bout de 15 minutes par défaut.
- Pas de conversion de devise.

## Tests réalisés (Swagger)
| Test | Attendu | Obtenu |
|---|---|---|
| Création avec solde 1000000 | 400 | 400 |
| Création avec solde 0 | 200 | 200 |
| Dépôt de 5000 | 200 | 200 |
| Retrait de 6000 (solde insuffisant) | 400 | 400 |

Non testés à ce jour : intérêts, compte courant (découvert), virement, suppression.

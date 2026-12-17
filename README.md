# BoutikPro — backend (étape 1 : fondations)

Application desktop Flutter de gestion commerciale 100 % hors ligne.
Ce dépôt contient la **couche locale embarquée** (il n'y a ni serveur ni API) :
base SQLite chiffrée, gestion de la clé, schéma complet, règles d'intégrité.
L'interface viendra après le backend.

## Contenu de l'étape 1

| Élément | Fichiers |
|---|---|
| Noyau : `Money` (GNF entier), `Quantity` (milli-unités), `Result`, erreurs, horloge | `lib/core/` |
| Clé de base : DPAPI + clé de récupération | `lib/data/security/` |
| Connexion SQLCipher (WAL, `synchronous=FULL`), sauvegarde avant migration | `lib/data/db/connection.dart` |
| Schéma Drift : **28 tables** (les 23 du cahier §9.5 + 5 de support) | `lib/data/tables/` |
| Triggers d'intégrité, données initiales, migrations | `lib/data/db/schema_extras.dart`, `seed_data.dart`, `app_database.dart` |
| Démarrage du socle (clé → base → migration) | `lib/data/db/bootstrap.dart` |
| Rôles et permissions par défaut | `lib/domain/auth/permissions.dart` |
| Tests | `test/` |
| Contrôle de faisabilité SQLCipher | `tool/sqlcipher_check.dart` |

Les 5 tables ajoutées : `role_permissions`, `article_unites` (unités multiples),
`numerotations` (compteurs sans trou), `reglements_fournisseurs` (dettes),
`releves_momo` (rapprochement Mobile Money).

## Installation (Windows)

1. Créer un projet Flutter vide, puis copier **par-dessus** les dossiers `lib/`,
   `test/`, `tool/` et les fichiers `pubspec.yaml`, `analysis_options.yaml`,
   `.gitignore` de cette archive :

   ```
   flutter create --platforms=windows --project-name boutikpro boutikpro
   ```

2. Installer les dépendances et générer le code Drift :

   ```
   flutter pub get
   dart run build_runner build --delete-conflicting-outputs
   ```

   Les versions de `pubspec.yaml` sont des plages (`^`). Si `pub get` signale un
   conflit, lancer `flutter pub upgrade` puis relancer la génération.

3. **SQLCipher sous Windows (risque n°1, à faire avant tout le reste).**
   Obtenir une `sqlcipher.dll` 64 bits (par exemple via `vcpkg install sqlcipher:x64-windows`,
   puis renommer la DLL produite en `sqlcipher.dll`), la placer dans
   `windows/native/sqlcipher.dll`, et l'ajouter à l'installation en bas de
   `windows/CMakeLists.txt` :

   ```cmake
   install(FILES "${PROJECT_SOURCE_DIR}/native/sqlcipher.dll"
     DESTINATION "${INSTALL_BUNDLE_LIB_DIR}" COMPONENT Runtime)
   ```

   Vérifier ensuite, en copiant aussi la DLL à la racine du projet :

   ```
   dart run tool/sqlcipher_check.dart
   ```

   Les 4 contrôles doivent être « OK » (SQLCipher chargé, mode WAL, fichier
   illisible en clair, mauvaise clé refusée). **Sans cela, ne pas aller plus loin** :
   l'application refuse d'ouvrir une base non chiffrée.

4. Lancer les tests :

   ```
   flutter test
   ```

   - Les tests de schéma utilisent SQLite standard en mémoire : déposer
     `sqlite3.dll` à la racine du projet si Windows ne la trouve pas.
   - Les tests de `sqlcipher_test.dart` sont ignorés automatiquement tant que
     `sqlcipher.dll` n'est pas disponible.

## Sécurité de la clé

```
DEK (32 octets aléatoires) ──► SQLCipher  (PRAGMA key = x'…', AES-256)
   ├─ protégée par Windows DPAPI ──────► keystore.json › protected_key   (usage quotidien)
   └─ chiffrée AES-256-GCM sous HKDF
      (clé de récupération 160 bits) ──► keystore.json › recovery        (secours)
```

- Aucun mot de passe n'entre dans la clé : **un mot de passe administrateur
  oublié ne fait pas perdre la boutique.**
- À la première installation, la **clé de récupération** (`7K3M-9XQ2-…`, 32
  caractères) est affichée **une seule fois** : l'imprimer et la ranger hors de
  l'ordinateur. `BootstrapResult.confirmRecoveryKey()` mémorise la confirmation ;
  tant qu'elle manque, l'application doit proposer `regenerateRecoveryKey()`.
- Copier `boutikpro.db` et `keystore.json` sur un autre PC ne suffit pas à lire la
  base (DPAPI est lié au compte Windows). Sur le nouveau PC :
  `BoutikProBootstrap.openWithRecoveryKey(...)` rouvre la base avec la clé de
  récupération.
- ⚠️ **`keystore.json` doit accompagner chaque sauvegarde** (étape 8). Sans lui,
  même la clé de récupération ne suffit pas : c'est lui qui contient la clé de
  la base chiffrée sous la clé de récupération.

Emplacement des données : `%LOCALAPPDATA%\BoutikPro\` (`boutikpro.db`,
`keystore.json`, `sauvegardes\`).

## Règles imposées par la base elle-même

Elles tiennent même si le code applicatif a un défaut (vérifiées par
`test/data/schema_test.dart`) :

| Règle du cahier | Garantie en base |
|---|---|
| Journal d'audit infalsifiable | `journal_audit` en ajout seul (UPDATE/DELETE refusés) ; hash en chaîne calculé par l'application (étape 2) |
| Numérotation sans trou, pas de suppression | Pièce numérotée : numéro, totaux, type et lignes figés, suppression refusée ; annulation par avoir |
| Historique de stock fiable | `mouvements_stock` en ajout seul ; le stock de l'article est mis à jour par trigger, atomiquement |
| Lots et péremptions | Reste d'un lot jamais négatif ; numéro de lot unique par article |
| Paiements Mobile Money | Référence de transaction obligatoire |
| Traçabilité des encaissements | Paiements immuables ; une correction = un paiement inverse |
| Clôture de caisse signée | Une seule session ouverte par caisse ; écart non nul ⇒ justification ; clôture signée immuable |
| Comptes | Jamais supprimés (désactivés) pour garder le journal cohérent |

## Conventions

- Montants : entiers en GNF, colonnes suffixées `_gnf`. Aucun `double`.
- Quantités : entiers en milli-unités (2,5 kg = 2500), colonnes suffixées `_milli`.
- Taux : points de base (18 % = 1800), colonnes suffixées `_bp`.
- Dates : secondes Unix UTC (défaut Drift).
- Valeurs énumérées : texte stable (`enums.dart`) avec contrainte CHECK en base.
- Les montants de ligne sont calculés par `Quantity.priceFor` (arrondi au GNF,
  demi éloigné de zéro).

## Limites connues de cette livraison

- Le code a été relu et validé par analyse syntaxique, et le schéma, les triggers
  et le seed ont été exécutés contre SQLite, mais **le projet n'a pas pu être
  compilé** dans l'environnement de rédaction (pas de SDK Dart). Les premières
  commandes à lancer (`build_runner`, `flutter test`) feront ressortir
  d'éventuels écarts de version : me les transmettre tels quels.
- Protection de clé : Windows uniquement (DPAPI). macOS (Keychain) et Linux
  (libsecret) suivront le même contrat `KeyProtector`.
- La base s'ouvre sur le fil principal (`NativeDatabase`). Passer en isolate
  (`createInBackground`) pourra se faire plus tard sans changer le reste.

## Sécurité applicative — étape 2

- Les mots de passe utilisent Argon2id (sel aléatoire de 16 octets). Les paramètres
  actuels sont 19 MiB de mémoire, 2 itérations et 1 degré de parallélisme.
- Repli documenté : PBKDF2-HMAC-SHA256 avec 100 000 itérations. Le benchmark
  est vérifié par les tests et doit rester sous 1 seconde sur un PC d'entrée de
  gamme.
- La politique exige au moins 8 caractères pour un mot de passe. Le PIN est
  réservé aux vendeurs et contient 4 à 6 chiffres.
- Après des échecs répétés, le compte est temporairement verrouillé. La
  temporisation du PIN est plus stricte que celle du mot de passe.
- Les sessions expirent après `securite.inactivite_minutes` (5 minutes par
  défaut). Les permissions sensibles utilisent toujours `requirePermission`.
- Le journal d'audit porte une chaîne SHA-256. La formule est
  `hash = SHA-256(hash_precedent || sérialisation canonique)`. Le premier
  maillon utilise 64 zéros. La protection est **détectable mais pas absolue** :
  sur un poste contrôlé par le commerçant, une personne ayant un accès technique
  peut modifier les données ou contourner les programmes.

## Catalogue et stock — étape 3

- Schéma v2 : ajout de `recherche_normalisee`, des sessions d'inventaire et
  des lignes d'inventaire.
- Recherche insensible aux accents et à la casse sur nom, référence et
  code-barres. La première implémentation utilise une colonne normalisée indexée.
- Entrées, sorties, ajustements et mouvements d'inventaire passent par
  `StockService` avec une transaction et une entrée d'audit.
- Coût moyen pondéré : `(stock ancien × coût ancien + quantité × coût neuf) /
  (stock ancien + quantité)`, arrondi au GNF le plus proche.
- Sorties FEFO : lot à expiration la plus proche. Un lot périmé n'est pas vendu
  sans la permission `stock.vendre_perime` et sans trace d'audit.
- Import initial CSV avec aperçu ligne par ligne. L'idempotence utilise
  code-barres ou référence. Export catalogue CSV/XLSX disponible.

## Clients et crédits — étape 4

- Téléphones guinéens normalisés au format `+224XXXXXXXX`.
- Fiches client avec plafond de crédit, historique, désactivation et détection
  des doublons téléphoniques.
- Carnet de crédit avec échéancier, imputation FIFO aux échéances les plus
  anciennes, soldes dérivés, ancienneté calculée à partir de l'horloge locale
  et annulation par paiement inverse.
- Rappels hors ligne à trois niveaux (rappel, relance, dernier avis), lettre PDF
  avec identité boutique et action « rappel effectué » auditée.
- Classement des meilleurs clients par chiffre d'affaires sur une période et
  export Excel.
- Infrastructure PDF réutilisable : `PdfDocumentBuilder`, police TTF embarquée
  pour les caractères accentués.

## Ventes — étape 5a

- Numérotation transactionnelle par type de pièce et année.
- Validation atomique : lignes figées, stocks sortants FEFO, coût mémorisé,
  totaux TTC/TVA et journal d'audit dans la même transaction.
- Prix TTC : TVA extraite par points de base avec arrondi GNF demi éloigné
  de zéro ; remise globale distribuée sur la TVA.
- Statut de paiement dérivé depuis montant payé et montant total.

## Paiements et caisse — étape 5b

- Paiement mixte espèces, Mobile Money, crédit et virement.
- Référence Mobile Money obligatoire ; rendu de monnaie calculé.
- Paiements immuables avec annulation par écriture inverse.
- Caisse avec fond initial, mouvements de caisse immuables, dépense, retrait
  personnel, approvisionnement et remboursement.
- Clôture avec espèces attendues, écart justifié et tolérance configurable.
- Signature SHA-256 reliant clôture, utilisateur et tête du journal d'audit.

## Documents et impression — étape 5c

- PDF A4 pour facture, proforma, bon de livraison et avoir via
  `SalesDocumentService` et `PdfDocumentBuilder`.
- Identité boutique, NIF/RCCM, lignes, total GNF et montant en toutes lettres.
- Police TTF embarquée pour les caractères français accentués.
- Impression système via `printing` et export des octets vers fichier/clé USB.
- Tickets thermiques 58/80 mm via ESC/POS, encodage accents CP1252,
  interface `RawPrinter`, imprimante Windows via spouleur et fausse imprimante
  pour les tests.

## Mobile Money — étape 5d

- Encaissements Orange Money/MTN MoMo liés à leur paiement et référence unique.
- Import CSV/Excel générique avec mapping configurable opérateur/référence/
  montant/date et aperçu avant insertion.
- Import idempotent par `(opérateur, référence)`.
- Rapprochement exact opérateur/référence/montant.
- Écarts distingués : montant différent, référence absente du relevé et ligne
  du relevé sans encaissement.
- Aucun format opérateur réel n'est codé en dur : les exemples réels devront
  servir à valider les colonnes et tests spécifiques.

## Achats et fournisseurs — étape 6

- Fiche fournisseur, désactivation et délai de paiement.
- Bons de commande brouillon → commandé → reçu partiellement → reçu → annulé.
- Numérotation dédiée `BC-AAAA-000001`, indépendante de la numérotation vente.
- Réceptions totales ou partielles atomiques, mouvements d'entrée achat et
  recalcul du coût moyen pondéré.
- Lots et péremptions conservés lors de la réception.
- Réglements fournisseurs immuables, écriture inverse et retours fournisseurs
  immuables diminuant la dette.
- Historique des prix d'achat par article/fournisseur.
- Liste de réapprovisionnement et brouillon de bon de commande.

## Rapports et conseiller — étape 7

- Indicateurs période : chiffre d'affaires, marge brute, panier moyen,
  top produits/top clients, créances, dettes, trésorerie et valorisation stock.
- Comparaison avec période précédente disponible par appels sur deux plages
  temporelles.
- Conseiller déterministe local : moyenne mobile configurable, couverture de
  stock en jours, rupture estimée, produits dormants, saisonnalité et relances.
- Historique minimal configurable pour éviter les conseils sur peu de données.
- Relevé d'activité microfinance PDF sur les douze derniers mois, sans données
  nominatives clients.
- Export période Excel et export complet en archive ZIP de tous les CSV métier
  avec manifeste JSON.

## Sauvegarde, restauration, licence et consolidation — étape 8

- Sauvegarde cohérente à chaud via l'API SQLite Backup, archive ZIP contenant
  `boutikpro.db`, `keystore.json`, manifeste et empreintes SHA-256.
- Validation d'archive, intégrité SQLCipher, copie de sécurité préalable avant
  restauration et retour arrière sur remplacement.
- Conservation des N sauvegardes locales et historique dans `sauvegardes`.
- Licence hors ligne Ed25519 ; code machine stable affiché en groupes lisibles.
  Une vérification locale détecte altération, mauvais poste, expiration et recul
  d'horloge, mais ne peut pas arrêter un binaire modifié par un attaquant.
- Outil séparé `tool/license_issuer.dart` : clé privée lue hors dépôt.
- Consolidation multi-boutiques : export JSON avec empreinte SHA-256 (non
  signature cryptographique), import idempotent remplaçant la même boutique/période
  et vue consolidée.
- Migration v6 : table des agrégats de consolidation.

## Étapes suivantes

Les étapes backend 1 à 8 sont documentées; l'API réelle est décrite dans
[docs/BACKEND_API.md](docs/BACKEND_API.md). La prochaine phase est l'interface
métier. Avant une mise en production, il reste notamment à vérifier la
restauration SQLCipher de bout en bout, configurer la clé publique Ed25519 de
production, et compléter les parcours automatiques/externe de sauvegarde.
#   b o u t i k P r o  
 
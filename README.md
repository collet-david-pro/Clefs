<div align="center">

# 🔑 Gestionnaire de Clés

<!-- hub:accroche -->Gérer les prêts, les retours et l'inventaire des clés d'un établissement scolaire, dans une application Windows sans installation.<!-- /hub:accroche -->

![Version](https://img.shields.io/badge/version-4.0.0-4f46e5)
![Windows](https://img.shields.io/badge/Windows-x64-0078d4)
![Sans installation](https://img.shields.io/badge/installation-aucune-0e8a5f)
![Licence MIT](https://img.shields.io/badge/licence-MIT-667085)

[Télécharger la dernière version](https://github.com/collet-david-pro/Clefs/releases) ·
[Historique des versions](CHANGELOG.md) ·
[Notice technique](NOTICE.md)

![Tableau de bord du Gestionnaire de Clés : statistiques, prêts en retard et alertes de stock](docs/images/app-tableau-de-bord.png)

</div>

---

## Le problème

<!-- hub:probleme -->

Dans un collège, une même clé ouvre souvent plusieurs portes, et les clés passent entre les mains de nombreuses personnes : personnels permanents, contractuels, intervenants, entreprises. Il faut pouvoir dire à tout moment qui détient quoi et quelles portes chacun peut ouvrir, et garder une trace signée de chaque remise. Avec le temps, le stock dérive aussi : clés perdues, cassées ou retrouvées. Le Gestionnaire de Clés réunit tout cela dans une seule application, pensée pour le secrétariat d'un établissement scolaire.

<!-- /hub:probleme -->

## ✨ Fonctionnalités

<!-- hub:fonctionnalites -->

- **Prêt par besoin** : on coche les portes à ouvrir, l'application propose le plus petit trousseau qui les ouvre.
- **Bon de remise PDF** : à chaque prêt, une page A4 prête à signer ; tous les bons en un seul PDF pour l'archivage.
- **Inventaire rapide** : on compte les clés présentes, le stock se met à jour tout seul (clés retrouvées, cassées, perdues).
- **Tout se retrouve en deux clics** : recherche globale, fiche de chaque clé, porte et personne, historique complet.
- **Personnalisable** : nom de l'établissement, logo, textes des bons, valeurs par défaut.
- **Simple à déployer** : un seul fichier `.exe`, aucune installation, utilisable à plusieurs sur un partage réseau.
- **Reprend vos anciennes données** : les bases des versions 1, 2 et 3 s'importent sans perte.

### En détail

| | |
|---|---|
| **Prêts** | Prêt par besoin avec trousseau minimal calculé, ajout ou retrait manuel, type ponctuel / permanent, date de retour prévue, agent enregistré |
| **Retours** | Unitaires ou groupés, état constaté conservé dans l'historique |
| **Stock** | Disponibilité calculée (total − réserve − sorties), alerte « erreur d'inventaire » si plus de clés sont sorties que le stock (signalé, jamais bloqué), inventaire rapide |
| **Référentiel** | Bâtiments, accès (portes, portails, zones), clés et portes qu'elles ouvrent, détenteurs (import d'une liste Excel) |
| **Consultation** | Tableau de bord, recherche globale (<kbd>Ctrl</kbd> + <kbd>K</kbd>), fiches détaillées, Qui a quoi ?, Plan de clés, Doublons, Historique filtrable |
| **Documents PDF** | Bon de remise (une page A4), archive de tous les bons, bilan du stock, plan de clés, rapport d'inventaire |
| **Exports Excel** | Clés, détenteurs, prêts en cours, historique (CSV ouvrable directement dans Excel) |
| **Données** | Import V1 / V2 / V3, sauvegardes et restauration, plusieurs postes sur un partage réseau |
| **Confort** | Mode clair / sombre, raccourcis clavier, aide intégrée pas à pas, confirmations avant les actions sensibles |

<!-- /hub:fonctionnalites -->

<table>
  <tr>
    <td align="center"><img src="docs/images/app-cles.png" alt="Liste des clés avec leur stock et leur disponibilité"><br><sub>Clés et stock</sub></td>
    <td align="center"><img src="docs/images/app-plan-de-cles.png" alt="Plan de clés : bâtiments, salles et clés qui les ouvrent"><br><sub>Plan de clés</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/pdf-bilan-stock.png" alt="Document PDF du bilan du stock de clés" width="380"><br><sub>Bilan du stock (PDF)</sub></td>
    <td align="center"><img src="docs/images/pdf-rapport-inventaire.png" alt="Document PDF du rapport d'inventaire avec les écarts" width="380"><br><sub>Rapport d'inventaire (PDF)</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/images/app-tableau-de-bord-sombre.png" alt="Tableau de bord affiché en mode sombre"><br><sub>Mode sombre</sub></p>

---

## 🚀 Prise en main en 7 étapes

### 1. Installer

<!-- hub:installation -->

1. Prérequis : un PC sous Windows 10 ou 11 (64 bits). Rien d'autre à installer : l'affichage utilise Microsoft Edge WebView2, fourni avec Windows 10 et 11.
2. Téléchargez `clefs-windows-amd64.zip` depuis la page [Releases du projet](https://github.com/collet-david-pro/Clefs/releases).
3. Décompressez-le dans un **dossier dédié** (par exemple `C:\Clefs-V4\` ou un dossier du partage réseau).
4. Double-cliquez sur `clefs-windows-amd64.exe`.

> **Note :** Windows peut afficher une alerte car l'exécutable n'est pas signé : **« Informations complémentaires » → « Exécuter quand même »**.

L'application range tout à côté d'elle :

```text
MonDossierClefs/
├── clefs-windows-amd64.exe
├── clefs.db        ← la base de données (à ne pas supprimer)
├── backups/        ← les sauvegardes
└── documents/      ← les PDF et exports Excel
```

<!-- /hub:installation -->

### 2. Reprendre vos données

Au premier lancement, l'**assistant d'import** s'ouvre. Choisissez le `clefs.db` de votre ancienne version (1, 2 ou 3) : la version est reconnue et un aperçu s'affiche avant d'importer. L'ancien fichier n'est jamais modifié.

Pas d'ancienne base ? Commencez à zéro ou chargez les données de démonstration.

![Assistant d'import qui reconnaît la version de l'ancienne base et affiche un aperçu](docs/images/app-import.png)

### 3. Personnaliser

**Paramètres → Établissement et documents** : nom et adresse de l'établissement, logo, titre et texte d'engagement des bons de remise, signataire, type de prêt et durée de retour proposés par défaut. Le bouton **« Aperçu d'un bon »** montre le résultat avant d'enregistrer.

![Écran des paramètres de l'établissement et des documents](docs/images/app-parametres.png)

### 4. Prêter des clés

**Nouveau prêt** (ou <kbd>Ctrl</kbd> + <kbd>N</kbd>) : choisissez la personne, cochez les portes qu'elle doit ouvrir… le trousseau se compose tout seul. Retirez ou ajoutez une clé si besoin, indiquez la date de retour, validez : le bon de remise est prêt à imprimer.

![Écran de nouveau prêt : choix de la personne, des portes et trousseau calculé](docs/images/app-nouveau-pret.png)

<p align="center"><img src="docs/images/pdf-bon-de-remise.png" alt="Bon de remise PDF sur une page A4, avec zone de signature" width="420"></p>

### 5. Suivre et enregistrer les retours

Un clic sur une personne, une clé ou une porte ouvre sa **fiche** : ce qu'elle détient, ce qu'elle ouvre, son historique, et les actions utiles (retour, nouveau prêt, réédition du bon). Le **tableau de bord** signale les retards, les erreurs de stock et les clés en doublon.

![Fiche d'un détenteur : clés détenues, portes ouvertes et historique](docs/images/app-fiche-detenteur.png)

### 6. Faire l'inventaire

**Inventaire** : comptez les exemplaires présents dans l'armoire. Le nouveau total (comptés + prêtés) et les écarts s'affichent en direct ; à la validation, un **rapport d'inventaire PDF** liste les écarts.

![Écran d'inventaire avec les exemplaires comptés et les écarts en direct](docs/images/app-inventaire.png)

### 7. Sauvegarder

**Sauvegardes → « Sauvegarder maintenant »** : une copie complète de la base dans `backups/`. À faire régulièrement, et toujours avant une mise à jour. La restauration fait elle-même une copie de sécurité avant de remplacer les données.

---

## 🔄 Passer d'une ancienne version à la V4

1. Fermez l'ancienne application **sur tous les postes**.
2. Installez la V4 dans un **nouveau dossier** (ne remplacez pas l'ancien).
3. Au premier lancement, importez le `clefs.db` de l'ancien dossier avec l'assistant.
4. Vérifiez le tableau de bord, puis faites une première sauvegarde.

Gardez l'ancien dossier jusqu'à ce que tout soit vérifié : il n'est jamais modifié.

Pour passer ensuite d'une V4 à une V4 plus récente : sauvegarde, fermeture sur tous les postes, remplacement du `.exe` dans le même dossier.

---

## ❓ Questions fréquentes

**Que signifie « erreur d'inventaire » ?** Plus d'exemplaires sont prêtés que le stock déclaré ne le permet. Le prêt n'est pas bloqué, mais il faut vérifier : un inventaire remet le stock d'aplomb.

**Plusieurs personnes peuvent-elles l'utiliser en même temps ?** Oui : placez le dossier sur un partage réseau. Les paramètres sont communs à tous les postes.

**Où sont mes données ?** Dans `clefs.db`, à côté de l'exécutable. Les sauvegardes sont dans `backups/`, les documents dans `documents/`.

**Faut-il internet ?** Non. Tout fonctionne hors ligne.

**Une aide est-elle intégrée ?** Oui : le menu **Aide** reprend ce guide pas à pas, avec un accès direct à chaque écran.

---

## 🤖 Fait avec l'IA

<!-- hub:ia -->

Conçu et codé par Claude (Claude Code, Anthropic). David Collet, secrétaire général du collège, a défini le besoin, testé chaque version en conditions réelles et validé chaque étape, jusqu'à la refonte complète de la V4.

<!-- /hub:ia -->

---

## 🛠 Pour les développeurs

### Stack technique

<!-- hub:stack -->

- **Go 1.25** : le moteur de l'application (règles de gestion, calcul du trousseau, imports, sauvegardes).
- **SQLite** (`modernc.org/sqlite`, pur Go, mode WAL) : la base de données, un simple fichier `clefs.db` utilisable par plusieurs postes à la fois.
- **gofpdf** et police Inter embarquée : la fabrication des documents PDF.
- **[Wails](https://wails.io) v2.16** (WebView2) : la fenêtre Windows native qui affiche l'interface.
- **Svelte 5 et TypeScript** : l'interface (écrans, formulaires, fiches).
- **Tailwind CSS 4 et icônes Lucide** : la mise en forme et les icônes ; tout est embarqué, rien n'est chargé depuis internet.
- **Tests** : `go test` (données, imports V1/V2/V3, inventaire, PDF, services) et `svelte-check`.

<!-- /hub:stack -->

### Structure

```text
main.go                 Point d'entrée Wails (dossier de travail, base, fenêtre)
internal/app/           Services appelés par l'interface (une méthode Go = une fonction JS)
internal/db/            SQLite : requêtes, migrations, sauvegardes, imports V1/V2/V3, paramètres
internal/business/      Logique métier pure (trousseau minimal, redondances)
internal/pdf/           Documents PDF au modèle de l'application
internal/export/        CSV compatible Excel
internal/natsort/       Tri naturel des numéros de clés
frontend/src/app.css    Thème : couleurs et composants (clair / sombre)
frontend/src/pages/     Un écran par fichier
docs/                   Images du README et outil de captures (docs/captures)
```

### Compiler

Prérequis sur le poste de développement uniquement : Go, Node.js, CLI Wails (`go install github.com/wailsapp/wails/v2/cmd/wails@v2.16.0`).

```powershell
.\build.ps1                # liaisons JS + build\bin\clefs.exe
.\build.ps1 -Test          # avec les tests Go et la vérification de l'interface
.\build.ps1 -Package       # + archive de distribution build\release\clefs-windows-amd64.zip
.\build.ps1 -Run           # lance l'application après compilation
```

Avec `make` : `make dev` (rechargement à chaud), `make build`, `make test`, `make check`, `make lint`.

Captures du README : `.\docs\captures\capture.ps1` (données fictives, aucune fenêtre ouverte).

Publication : un tag `v*` déclenche [la CI](.github/workflows/release.yml) (tests, build Windows x64, release GitHub) ; `create-release.sh` vérifie que le tag correspond à la version du code.

La notice technique complète est dans [NOTICE.md](NOTICE.md) ; l'historique des versions dans [CHANGELOG.md](CHANGELOG.md).

---

## 📄 Licence

Distribué sous licence **MIT** — voir [LICENSE](LICENSE). Police Inter : SIL Open Font License (`internal/pdf/fonts/OFL.txt`).

Conçu par **COLLET David** — Secrétaire Général, Collège Victor Hugo, Chauny (02300). Code réalisé par IA (Claude, Anthropic) sous sa direction.

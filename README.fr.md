# Romstalgia

**[English](README.md)** · Français

**Gestionnaire de collections de jeux rétro pour Windows.** Romstalgia compare vos ROMs aux catalogues de référence
(fichiers DAT de TOSEC, No-Intro, Redump, MAME, FinalBurn Neo…) ou à vos propres catalogues, vous dit ce qui est
complet, mal rangé, manquant ou inconnu, range vos fichiers dans les zips officiels, et copie vos jeux sur une
Recalbox, une Batocera, un MiSTer ou dans LaunchBox.

Romstalgia est gratuit. Il ne contient et ne télécharge aucun jeu : il gère les copies que vous possédez.

<a href="https://alternativeto.net/software/romstalgia/about/?utm_source=badge&utm_medium=referral" target="_blank"><img src="https://alternativeto.net/static/badges/badge-compact-color.svg" alt="Romstalgia | AlternativeTo" width="171" height="55" /></a>

![Romstalgia : une collection TOSEC, son arborescence et les jeux d'un DAT](images/main.fr.png)

## Ce qu'il fait

Romstalgia est un gestionnaire de ROMs : il compare vos fichiers aux DATs de référence, vous montre ce que vous avez et
ce qui manque, et met votre collection en ordre.

- **Vérifier** : vos dossiers, zips et 7z sont comparés aux DATs de TOSEC, No-Intro, Redump, MAME et d'autres, ou à vos
  propres catalogues. Chaque jeu est complet, à ranger, partiel ou manquant ; les fichiers inconnus et les doublons sont
  listés.
- **Ranger sans risque** : « Ajouter des ROMs… » et « Réparer la collection… » renomment et rangent vos fichiers comme
  le DAT l'attend, toujours après un aperçu, et rien n'est effacé sans passer par la corbeille.
- **Savoir ce qui manque** : voyez où en est chaque collection et chaque machine, et exportez les titres manquants en
  fixdat.

Aussi au programme : infos et jaquettes depuis ScreenScraper, listes, et copie de vos jeux vers une Recalbox, une
Batocera, un MiSTer ou LaunchBox. Tout est expliqué dans le [guide de l'utilisateur](docs/fr/index.md).

| | |
|---|---|
| ![Grille avec les jaquettes ScreenScraper](images/grid.fr.png) | ![État de toutes les collections](images/collections.fr.png) |
| **Grille** : jaquettes, ou le support du jeu dessiné par Romstalgia | **État de toutes les collections** d'un coup d'œil |
| ![Synchroniser une Recalbox](images/sync.fr.png) | |
| **Synchroniser un appareil** : listes, `gamelist.xml`, `.m3u`, BIOS, émulateurs | |

## Télécharger et installer

1. Téléchargez le dernier `Romstalgia-<version>-win-x64.zip` sur la page des
   **[versions](https://github.com/TiticBE/Romstalgia/releases/latest)**.
2. Décompressez-le où vous voulez (par exemple `C:\Romstalgia` ou une clé USB) et lancez **`Romstalgia.exe`**.

Rien d'autre à installer. Romstalgia est portable : ses données (base, réglages, médias) sont gardées dans le dossier
`Data`, à côté de l'exécutable. Les nouvelles versions sont proposées au démarrage et s'installent d'un clic.
**Configuration** : Windows 10 (version 1809 ou plus récente) ou Windows 11, 64 bits (x64).

### Avertissement de Windows au premier lancement

Romstalgia n'est pas encore signé numériquement. Au premier lancement, Windows peut afficher « Windows a protégé votre
ordinateur » : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Cet avertissement vient de
ce que le fichier est récent et peu téléchargé, pas d'un problème détecté. La somme SHA-256 de chaque zip est publiée à
côté de lui (`.sha256`) si vous voulez le vérifier.

## Premiers pas

1. **Créez une collection** (écran d'accueil) : une collection de DATs, ou un catalogue personnel.
2. **Importez ses DATs** : le pack zippé ou un dossier de DATs.
3. **Choisissez son dossier racine**, celui où sont (ou seront) vos ROMs.
4. **Scannez la collection**, puis ajoutez des ROMs ou réparez ce qui est à ranger.

Le guide détaille chaque étape : **[Guide de l'utilisateur](docs/fr/index.md)**.

## Aide et suggestions

- Une question, une idée, un mot sur Romstalgia : écrivez dans les
  **[Discussions](https://github.com/TiticBE/Romstalgia/discussions)** (en français ou en anglais).
- Quelque chose qui ne marche pas : ouvrez un **[ticket](https://github.com/TiticBE/Romstalgia/issues)**. Joignez si
  possible le diagnostic (menu « ⋯ » › « Diagnostic » › « Copier le diagnostic »).
- Les questions courantes : **[FAQ](docs/fr/faq.md)**.

## Licence

Romstalgia est un freeware : gratuit pour un usage personnel et non commercial, code fermé, tous droits réservés. Voir
`LICENSE.txt` dans le zip, ainsi que `THIRD-PARTY-NOTICES.txt` pour les composants tiers.

Merci aux projets dont Romstalgia utilise les données : TOSEC, No-Intro, Redump, MAME, FinalBurn Neo, ScreenScraper et
Recalbox.

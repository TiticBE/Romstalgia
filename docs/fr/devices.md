# Appareils

[← Sommaire](index.md)

Romstalgia copie vos jeux sur vos appareils et garde la trace de ce qu'il y a mis. **Synchroniser un appareil…**
(barre d'outils) ouvre la fenêtre des profils : un profil par appareil, avec son dossier ou son partage réseau, les
listes à y envoyer et ses options. La fenêtre n'affiche que les options que ce type d'appareil sait faire.

Les appareils sont **communs à toutes les collections**, et les listes s'y cochent **par leur nom** : cocher
« Recalbox » envoie la liste « Recalbox » de chaque collection (TOSEC, Peter Putnik…), même celle créée plus tard ;
cocher « Favoris » envoie les favoris de toutes les collections. L'infobulle d'un nom dit quelles collections ont une
liste de ce nom. Une liste renommée reste envoyée sous son nouveau nom. Un jeu présent dans deux collections n'est copié
qu'une fois.

Le **dossier de chaque machine** sur l'appareil est proposé d'après le nom de la machine ou du DAT (« Atari ST -
Peter Putnik - HD Adaptations » va dans `atarist`). Il se tape dans son champ ou se choisit avec le bouton à côté,
dans la liste des dossiers connus (« Atari ST — atarist ») et de ceux déjà présents sur l'appareil. Vide : la machine
n'est pas copiée.

![Synchroniser une Recalbox](../../images/sync.fr.png)

## Principes communs

- **Seuls les jeux complets** des listes choisies sont copiés.
- Un **aperçu** montre ce qui sera copié, remplacé ou retiré, et la place nécessaire.
- Romstalgia ne retire **que ce qu'il a mis lui-même** ; les fichiers retirés vont dans `_Romstalgia Trash` sur
  l'appareil.
- Une **réserve** de place (5 % du disque, entre 2 et 10 Go) est laissée à l'appareil pour son cache, ses sauvegardes et
  ses captures.
- **Ce qui change sur l'appareil revient** : un favori ajouté ou retiré sur l'appareil l'est aussi dans Romstalgia ; le
  côté qui a changé depuis la dernière synchronisation l'emporte, et l'aperçu le montre. Les **statistiques de jeu**
  (parties, temps joué, dernière partie) sont relues et s'affichent sur la fiche.

## Recalbox

Dossier : la carte SD, un disque, ou le partage réseau `\\RECALBOX\share`.

- Chaque jeu va dans le dossier de sa machine ; `gamelist.xml` est complété (nom, année, éditeur, favoris, médias,
  résumé, manuel, genre) sans écraser ce que Recalbox a écrit.
- **Jeux sur plusieurs disquettes ou disques** : un `.m3u` les lance, les disquettes sont masquées.
- **Jeux sur plusieurs pistes** : copiés décompressés, feuille et pistes côte à côte ; un jeu possédé en `.chd` part en
  `.chd`.
- **Formats lisibles** : les jeux qu'un système de la Recalbox ne lit pas (d'après son `_readme.txt`) sont signalés et
  laissés de côté.
- **Émulateur par machine et par jeu** : dans le profil, chaque machine peut prendre un des émulateurs de Recalbox ;
  sur la fiche d'un jeu, un émulateur pour ce jeu. Le choix est écrit dans les fichiers `.recalbox.conf` à côté des ROMs ;
  une clé écrite à la main y est gardée, et signalée.
- **Options** du cœur (modèle de la machine : Atari ST, Amiga, Thomson, Atari 8 bits…), par machine ou par jeu, dans les
  fichiers `.core.cfg`.
- **Jeux Atari ST pour disque dur** (adaptations de Peter Putnik…) : reconnus d'après leurs fichiers, ils sont envoyés
  sous une forme que hatariB lance directement, le dossier du jeu servant de lecteur C:. Un `.m3u` démarre le jeu tout
  seul quand son programme est sûr, sinon sur le bureau ; le dossier est masqué pour EmulationStation et ce que le jeu y
  écrit (sauvegardes, scores) est gardé.
- **BIOS** : vérification du dossier `bios` d'après la liste de Recalbox, et copie des BIOS manquants trouvés dans
  n'importe quelle collection, celles de l'appareil d'abord. Quand plusieurs fichiers conviennent (le TOS de l'Atari ST
  existe en plusieurs versions et pays), Romstalgia écarte les copies abîmées et prend le pays du clavier de Windows
  (un clavier belge AZERTY donne le TOS français), sinon l'anglais. Un BIOS déjà présent n'est jamais remplacé.
- **État du disque…** : relu sans rien écrire, il montre les fichiers de Romstalgia, les orphelins d'anciennes
  synchronisations, les copies faites à la main (à adopter dans une liste), les fichiers inconnus, manquants ou abîmés et
  la place par machine. Le ménage se choisit fichier par fichier. Les fichiers de Recalbox (`gamelist.xml`, sauvegardes,
  BIOS…) ne sont jamais touchés.
- Sur le réseau, EmulationStation peut être relancé à la fin.

## Batocera

Se règle comme une Recalbox : dossier `roms` ou partage `\\BATOCERA\share`, dossier de chaque machine sous son nom
Batocera, `.m3u`, `gamelist.xml` avec favoris et médias, BIOS manquants copiés. Les formats lus sont pris dans le
`_info.txt` de chaque système. Sur le réseau, Romstalgia recharge les listes de jeux à la fin, une fois **Enable public
web access** activé dans les options développeur de Batocera.

## MiSTer

Copie dans `games\<cœur>` de la carte SD, d'une clé USB ou d'un partage (NES, SNES, MegaDrive, PSX, Amiga…), sans
liste de jeux. Les BIOS manquants sont posés dans le dossier du cœur sous le nom qu'il attend (`boot0.rom`…), dont le
TOS de l'Atari ST (`games\AtariST\TOS.IMG`, chargé au démarrage du cœur), les Kickstart de l'Amiga (`KICK.ROM`,
`a500.rom`, `a1200.rom`, `CD32.rom`…), l'OS et le BASIC de l'Atari 800, le BIOS du Mega CD, de la Saturn et de l'Atari 7800
(celui de la région du clavier : Europe pour un clavier européen) et les fichiers de la Neo Geo (`000-lo.lo`, `sfix.sfix`,
`neo-epo.sp1`, `sp-s2.sp1`, `uni-bios.rom`), pris aussi dans un jeu `neogeo` de MAME.

Les jeux d'**arcade MAME** vont dans `games\mame`, avec leur jeu parent et leur BIOS. Le MiSTer ne les lance pas
directement : chaque jeu d'arcade du menu est un fichier `.mra` du dossier `_Arcade` (installé par `update_all`), qui
dit quel cœur charger et quelles ROMs prendre dans ces zips. Il faut donc ce `.mra`, et un set MAME dont les ROMs sont
celles qu'il attend.

Pour l'Atari ST, Romstalgia signale les formats que le MiSTer ne lit pas : il lit `.st`, `.stx`, `.scp` et `.ipf`, mais
pas `.msa`. Les `.stx`, `.scp` et `.ipf` demandent un MiSTer du 3 décembre 2026 ou plus récent et un core Atari ST du
11 novembre 2026 ou plus récent (pour l'instant en version « unstable ») ; les `.ipf` demandent aussi le fichier
`libcapsimg.so` dans `linux` sur la carte ; le MiSTer ne les lit pas dans un zip, Romstalgia les copie donc décompressés.

Les **jeux Atari ST pour disque dur** (adaptations de Peter Putnik…) vont tous dans une image de disque dur,
`games\AtariST\Romstalgia.vhd` : un dossier par jeu dans `C:\GAMES`, avec un pilote libre pour démarrer. Romstalgia la refait
quand les jeux de la liste changent, en gardant ce que les jeux y ont écrit (sauvegardes, scores) ; celles d'un jeu
retiré vont dans la corbeille de la carte. Pour jouer :

1. dans le cœur Atari ST, ouvrir le menu (F12), puis **System**, et monter `Romstalgia.vhd` dans **HDD0** ;
2. redémarrer le cœur (**Reset**) : le TOS démarre depuis l'image et affiche son bureau avec le lecteur C: ;
3. ouvrir `C:\GAMES`, le dossier du jeu, et lancer son programme (`RUNME.TOS` le plus souvent).

Le MiSTer garde l'image montée d'une fois sur l'autre. Synchroniser quand le cœur ne tourne pas : une image remplacée
pendant une partie perdrait ce que le jeu y écrit ensuite. L'image fait 512 Mo au plus ; les jeux qui n'y tiennent pas
sont signalés.

## LaunchBox

Un profil LaunchBox (Windows) copie les jeux dans le dossier de jeux de leur plateforme et les inscrit dans
`Data\Platforms\<plateforme>.xml` ; chaque nom de liste devient une playlist (une pour toutes les collections), les
favoris la case « Favori », les médias vont dans les dossiers d'images, de vidéos et de manuels. Un jeu déjà dans LaunchBox est repris tel quel. Romstalgia refuse
d'écrire pendant que LaunchBox ou Big Box tourne, et sauvegarde chaque fichier XML avant de le réécrire
(`Backups\Romstalgia`).

## Carte SD ou clé USB

**Copier sur une carte SD ou une clé USB…** (barre d'outils) : les jeux complets d'un dossier, avec les mêmes filtres,
en zips ou décompressés. Relancer la copie met la carte à jour.

## Sauvegardes des jeux

À chaque synchronisation, Romstalgia relève les sauvegardes des jeux sur l'appareil, sans jamais rien y modifier :

- **Recalbox** : sauvegardes de cartouche (`.srm`), instantanés (`.state`…) avec leur capture, disquettes de
  sauvegarde, instantanés d'Amiberry ;
- **Batocera** et **MiSTer** : sauvegardes et instantanés ;
- **LaunchBox** : sauvegardes de l'émulateur lancé pour chaque jeu (RetroArch, Hatari, Altirra, WinUAE, Amiga Forever).

Chaque sauvegarde garde ses 20 dernières versions (sauf celles marquées **Toujours garder**). La fiche du jeu les
montre ; **Restaurer sur…** remet une version sur un appareil où le jeu tourne avec le même cœur, le fichier en place
étant toujours gardé avant. Une sauvegarde peut ainsi passer d'une Recalbox à l'autre, ou de la Recalbox à LaunchBox.
La restauration vers Batocera et MiSTer n'est pas encore possible.

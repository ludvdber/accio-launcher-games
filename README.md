<div align="center">

# ⚡ Accio Launcher — Catalogue de Jeux

### Catalogue et réglages d'Accio Launcher

[![Jeux disponibles](https://img.shields.io/badge/jeux_disponibles-9%2F9-d6a72c?style=for-the-badge&labelColor=0d0d1a)]()
[![Catalogue](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fludvdber%2Faccio-launcher-games%2Fmain%2Fgames.json&query=%24.catalog_version&label=catalog_version&color=27ae60&style=for-the-badge&labelColor=0d0d1a)](games.json)
[![Langues](https://img.shields.io/badge/langues-FR%20·%20EN%20·%20ES-9b59b6?style=for-the-badge&labelColor=0d0d1a)]()
[![Launcher](https://img.shields.io/badge/launcher-AccioLauncher-3776ab?style=for-the-badge&labelColor=0d0d1a)](https://github.com/ludvdber/AccioLauncher)

*Ce dépôt contient le catalogue lu par [Accio Launcher](https://github.com/ludvdber/AccioLauncher).*

**Il faut posséder les jeux.** Accio part de votre copie légale de chaque jeu : ce projet ne distribue aucun
jeu.
*You must own the games: Accio starts from your own legal copy, and this project does not distribute any games.*

</div>

---

## 📦 Comment ça fonctionne

Ce repo sert de **source de données** pour Accio Launcher :

- **`games.json`** — Le catalogue maître que le launcher télécharge au démarrage pour connaître les jeux pris en charge et leurs versions
- **`tables/`** — Les empreintes qui permettent de reconnaître votre copie et de savoir ce qu'il faut corriger
- **`configs/`** — Historique des fichiers .ini et des réglages graphiques par jeu ; pour les changements de chaque
  version, `games.json` fait foi (`versions`, champ `changes`)

Le launcher vérifie automatiquement ce repo au démarrage. Quand une mise à jour est
publiée ici, tous les launchers la détectent — **sans qu'une nouvelle version du
launcher soit publiée**. C'est le principe : le catalogue vit sa propre vie.

---

## 🎮 État du catalogue

| # | Jeu | ID | Année | Installé |
|:-:|-----|:--:|:-----:|:--------:|
| I | Harry Potter à l'École des Sorciers | `hp1` | 2001 | 466 Mo |
| II | Harry Potter et la Chambre des Secrets | `hp2` | 2002 | 664 Mo |
| III | Harry Potter et le Prisonnier d'Azkaban | `hp3` | 2004 | 1,8 Go |
| IV | Harry Potter et la Coupe de Feu | `hp4` | 2005 | 2,5 Go |
| V | Harry Potter et l'Ordre du Phénix | `hp5` | 2007 | 5,8 Go |
| VI | Harry Potter et le Prince de Sang-Mêlé | `hp6` | 2009 | 4,3 Go |
| VII | Reliques de la Mort — Partie 1 | `hp7a` | 2010 | 6,9 Go |
| VIII | Reliques de la Mort — Partie 2 | `hp7b` | 2011 | 7,5 Go |
| — | Harry Potter : Coupe du Monde de Quidditch | `qwc` | 2003 | 861 Mo |

> **Installé** est la taille du jeu complet : le plus grand `size_mb` de ses versions. Une version qui n'apporte que des
> correctifs déclare 1 Mo.

---

## 🗂️ Structure du repo

```
accio-launcher-games/
├── games.json              ← Catalogue maître (lu par le launcher)
├── classement.json         ← Classement du mode course
├── README.md
├── configs/                ← Historique des configs par jeu (rien pour Quidditch)
│   ├── hp1/  (HP.ini, User.ini, CHANGELOG.md)
│   ├── hp2/  (Game.ini, User.ini, CHANGELOG.md)
│   ├── hp3/  (réglages graphiques d'origine et de la v1.0, CHANGELOG.md)
│   └── hp4/ … hp7b/  (d3d9.ini du correctif, CHANGELOG.md)
├── tables/                 ← Empreintes de chaque version, pour l'import
├── tools/                  ← Contrôle du catalogue, lancé par la CI
└── Releases (onglet GitHub)          ← Bandes-annonces (`trailers-v1`)
```

---

## 🆕 Comment une mise à jour fonctionne

1. Le correctif est préparé, puis une nouvelle table est ajoutée dans `tables/`
2. `games.json` est mis à jour avec la nouvelle version et l'empreinte de sa table
3. **Les traductions sont complétées** (voir ci-dessous)
4. `catalog_version` est incrémenté — sinon les launchers déjà en cache ignorent le fichier
5. Au prochain lancement, Accio Launcher détecte la mise à jour et la propose

> ⚠️ **`catalog_version` doit être STRICTEMENT supérieur** à celui en cache pour
> qu'un launcher relise le fichier. Oublier de l'incrémenter est l'erreur classique :
> tout semble correct côté dépôt, et rien ne bouge côté utilisateurs.

### 🔐 Empreintes SHA-256

Une table n'est jamais réécrite : une nouvelle version a son propre fichier, et `table_sha256`,
dans `games.json`, le vérifie avant toute utilisation.

---

## 📺 Bandes-annonces

Depuis la **1.0**, les vidéos ne sont **plus embarquées dans l'exécutable**. Deux
d'entre elles suffisaient à le faire passer de 74 à **160 Mo** ; les huit (Quidditch
n'en a pas) l'auraient mené au-delà de 500 Mo, pour un ornement dont tout le monde ne veut
pas. Elles sont donc publiées ici, en pièces jointes de release, et le launcher
les propose au premier lancement (case cochable, poids annoncé) puis dans
**Paramètres → Son et image**, où l'on peut les ajouter ou les supprimer.

### Nom des fichiers

Une pièce jointe par jeu, nommée d'après l'**identifiant du catalogue**. Quidditch (`qwc`)
n'a pas encore la sienne :

| Jeu | Fichier à publier |
|---|---|
| HP1 — École des Sorciers | `hp1_video.mp4` |
| HP2 — Chambre des Secrets | `hp2_video.mp4` |
| HP3 — Prisonnier d'Azkaban | `hp3_video.mp4` |
| HP4 — Coupe de Feu | `hp4_video.mp4` |
| HP5 — Ordre du Phénix | `hp5_video.mp4` |
| HP6 — Prince de Sang-Mêlé | `hp6_video.mp4` |
| HP7 — Reliques de la Mort, partie 1 | `hp7a_video.mp4` |
| HP7 — Reliques de la Mort, partie 2 | `hp7b_video.mp4` |

Format : **MP4 (H.264 + AAC)**, c'est ce que lit Qt Multimedia sans codec
supplémentaire. La vidéo est peinte en fond de fiche, donc pas de sous-titres
incrustés ni de logo dans un coin : le titre et les boutons passent par-dessus.

### Créer la release

| Champ | Valeur |
|---|---|
| **Tag** | `trailers-v1` |
| **Cible** | `main` |
| **Titre** | Bandes-annonces — v1 |
| **Brouillon** | non — voir ci-dessous |

Le **tag fait partie de l'URL de téléchargement**
(`…/releases/download/<tag>/<fichier>`) : il doit correspondre exactement à ce
que `games.json` déclare. Le changer, c'est changer les huit URLs.

> ⚠️ **Une release en brouillon n'existe pas pour le launcher.** Ses pièces
> jointes ne sont servies qu'à un compte authentifié : le téléchargement répond
> 404 chez l'utilisateur, et l'API ne publie ni sa taille ni son empreinte.
> Publier pour de bon, ou ne pas déclarer le bloc.

Description — elle n'a aucun rôle technique, personne ne la lit depuis le
launcher ; elle sert à ce qu'on sache, dans six mois, ce qu'il y a dedans :

```markdown
Bandes-annonces des jeux du catalogue, téléchargées à la demande par Accio
Launcher et jouées en fond de fiche.

Elles ne sont plus embarquées dans l'exécutable depuis la 1.0 : deux d'entre
elles le faisaient passer de 74 à 160 Mo. Le launcher les propose au premier
lancement et dans Paramètres → Son et image, où l'on peut les ajouter ou les
supprimer à tout moment.

Ces fichiers ne sont pas nécessaires pour jouer.

Format : MP4 (H.264 + AAC). Un fichier par jeu, nommé d'après l'identifiant
du catalogue : hp1_video.mp4 … hp6_video.mp4, hp7a_video.mp4, hp7b_video.mp4.
```

### Écrire le bloc : `tools/sync_trailers.py`

**Ne remplissez pas le bloc à la main.** Une fois la release publiée, depuis le
dépôt du launcher :

```bash
python tools/sync_trailers.py src/data/games.json ../accio-launcher-games/games.json --bump
```

Il lit la release, y trouve les `<id>_video.mp4`, et écrit URL et `size_mb`
d'après ce qui y est **réellement publié** — dans les DEUX fichiers, qui doivent
rester identiques. Il préserve CRLF et indentation, il est rejouable, et il
signale les vidéos sans jeu correspondant comme les jeux sans vidéo.

`--tag trailers-v2` pour une autre release, `--version 2.0` pour re-versionner
tout le monde, `--bump` pour incrémenter `catalog_version` au passage.

### Le bloc `trailers` de `games.json`

```jsonc
"trailers": {
  "hp1": {
    "version": "1.0",
    "url": "https://github.com/ludvdber/accio-launcher-games/releases/download/trailers-v1/hp1_video.mp4",
    "size_mb": 82,
    "sha256": "3943ad41…"
  }
}
```

- **`version`** — c'est elle qui déclenche un re-téléchargement. Le fichier est
  rangé chez l'utilisateur sous `hp1_video_v1.0.mp4` : tant que la version ne
  bouge pas, rien n'est retéléchargé ; dès qu'elle change, l'ancienne est
  supprimée et la nouvelle arrive. **Sans ce numéro, une bande-annonce améliorée
  ne remplacerait jamais l'ancienne**, puisque le nom de la pièce jointe, lui,
  ne change pas.
- **N'y déclarez que ce qui existe.** Huit entrées dont six répondent 404, ce
  sont six échecs à chaque tentative. Le catalogue se met à jour à distance :
  ajoutez les autres au fur et à mesure, sans republier le launcher.
- **`sha256`** — l'empreinte publiée par GitHub : un fichier qui n'a pas la sienne est refusé.
- **`size_mb`** sert au libellé du bouton et au garde-fou de taille. Le poids
  réel publié par GitHub le remplace dès qu'il est connu.
- **Pas de `sha256` à la main** : GitHub publie l'empreinte de chaque pièce jointe, et le launcher la lit.
- **`url` en https** — une autre valeur est écartée à la lecture.

### Améliorer une bande-annonce

1. Publier le nouveau fichier (même nom) dans une release — `trailers-v2` par
   exemple, ou en remplaçant la pièce jointe.
2. Rejouer `tools/sync_trailers.py` avec `--tag`, `--version` et `--bump` : il
   met à jour l'`url`, la taille, la `version` et `catalog_version` d'un coup.

À la main, ce serait quatre champs à changer sans en oublier un, dans deux
fichiers qui doivent rester identiques.

L'ancien fichier est supprimé du disque de l'utilisateur avant que le nouveau ne
soit téléchargé — le dossier ne grossit pas à chaque révision.

---

## 🌍 Traductions du catalogue

Depuis la **v0.16**, chaque jeu et chaque version portent un bloc `i18n` qui
traduit les champs visibles par l'utilisateur — `name`, `description`,
`warning`, `controller_note` et `changes`. Les champs techniques (URLs, tailles, `executable`, `ini_patches`…)
n'y figurent jamais.

```json
{
  "name": "Harry Potter à l'École des Sorciers",
  "i18n": {
    "en": { "name": "Harry Potter and the Philosopher's Stone" },
    "es": { "name": "Harry Potter y la piedra filosofal" }
  }
}
```

Les traductions vivent **ici** et non dans le launcher, parce que ce catalogue se
met à jour à distance, indépendamment des releases : un jeu ajouté doit pouvoir
arriver déjà traduit, sans republier l'exécutable.

Le français reste la source. Une langue absente, ou un champ absent d'une langue,
retombe simplement sur le français — une traduction partielle ne casse rien.

### Vérifier après une modification

Les blocs `i18n` sont la source : une traduction s'écrit à la main, dans ce
fichier et dans la copie embarquée du launcher. Depuis le dépôt du launcher :

```bash
python tools/verifier_i18n_catalogue.py ../accio-launcher-games/games.json
```

Le script **n'écrit rien** : il liste, langue par langue, chaque texte qui n'a
pas sa traduction (code de sortie 1 s'il en manque). C'est le garde-fou qui évite
qu'un nouveau jeu ou une nouvelle ligne de changelog reste en français pour les
anglophones et les hispanophones.

> Écrivez toujours le JSON avec `ensure_ascii=False`. Sinon les accents partent en
> `\uXXXX`, le fichier devient illisible en revue de PR, et plus personne ne peut
> contribuer une correction.

---

## 🔁 Rester synchrone avec le launcher

Le launcher embarque une copie de `games.json` (`src/data/games.json`) qui sert de
**repli toujours disponible** : premier lancement sans réseau, GitHub en panne,
utilisateur hors ligne. Entre l'embarqué et le distant, **le `catalog_version` le
plus élevé gagne**.

Les deux fichiers doivent donc rester alignés. Un chemin `executable` corrigé ici
mais pas là-bas produit un échec de lancement silencieux chez qui n'a pas encore
reçu le catalogue distant.

---

## ✉️ Demande de retrait / Takedown requests

Vous êtes titulaire de droits sur un fichier de ce dépôt ? Ouvrez une
[issue](https://github.com/ludvdber/accio-launcher-games/issues) en indiquant le fichier concerné : il est
retiré sous 48 heures, sans discussion. Aucun don ni aucune contrepartie n'est lié à ces
fichiers.

*If you hold rights to a file in this repository, open an [issue](https://github.com/ludvdber/accio-launcher-games/issues)
naming it: it is removed within 48 hours. No donation or payment is tied to these files.*

## ⚖️ Avertissement légal

Accio part de votre copie de chaque jeu, et vous devez la posséder légalement. Ce projet
ne distribue aucun jeu.

Les jeux Harry Potter sont la propriété intellectuelle de Warner Bros. Entertainment Inc. et Electronic Arts Inc. Ce projet n'est ni affilié, ni approuvé, ni sponsorisé par ces entreprises.

---

<div align="center">

*Utilisé par [⚡ Accio Launcher](https://github.com/ludvdber/AccioLauncher)*

</div>

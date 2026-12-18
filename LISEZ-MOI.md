# Site Arlequine Nasiaku — mode d'emploi

## Où est quoi

| Dossier ou fichier | Contenu |
| --- | --- |
| `_projets/` | Les projets en **français**, un fichier `.md` par projet |
| `_projects/` | Les mêmes projets en **anglais**, avec le **même nom de fichier** |
| `images/nom-du-projet/` | Les photos du projet (JPG, environ 2000 px de large au maximum) |
| `a-propos/` et `en/about/` | La page À propos, en français et en anglais |
| `_data/nav.yml` | Le menu du site |
| `assets/style.css` | Couleurs, polices, mise en page |

## Ajouter un projet

1. Crée un dossier `images/mon-projet/` et dépose-y les photos.
2. Dans `_projets/`, crée `mon-projet.md` en copiant `les-gachets.md`, puis modifie :
   - `title` : le titre ;
   - `annee`, `lieu`, `role` ;
   - `rubriques` : une ou plusieurs de `architecture`, `etudes`, `escaliers`, `photographie`, `videos-et-sons`, `textes`. Exemple : `[etudes, escaliers]` ;
   - `couverture` : la photo principale ;
   - `images` : la liste des photos, chacune avec sa légende.
3. Sous les trois tirets `---`, écris le texte du projet.
4. Fais la même chose dans `_projects/mon-projet.md` en anglais.

Un projet peut être dans plusieurs rubriques : un escalier dessiné pendant les études peut aller dans **Études** et dans **Escaliers**.

## Vidéo et son

Dans le texte d'un projet, colle le code d'intégration (« Embed ») fourni par Vimeo, YouTube ou SoundCloud. Pour un MP3 léger déposé dans `images/mon-projet/` :

```html
<audio controls src="/images/mon-projet/son.mp3"></audio>
```

## Mettre en ligne

Chaque modification enregistrée sur GitHub (« Commit changes ») met le site à jour en une à deux minutes.

## Images dans le texte

Une image seule, avec sa légende :

```html
<figure><img src="/images/mon-projet/photo.jpg" alt="description"><figcaption>Légende</figcaption></figure>
```

Deux images côte à côte (avant / après) :

```html
<div class="paire">
<figure><img src="/images/mon-projet/avant.jpg" alt=""><figcaption>Avant</figcaption></figure>
<figure><img src="/images/mon-projet/apres.jpg" alt=""><figcaption>Après</figcaption></figure>
</div>
```

Laisse une ligne vide avant et après chaque bloc.

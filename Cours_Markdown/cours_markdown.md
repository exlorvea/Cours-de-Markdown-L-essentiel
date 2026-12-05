# Cours de Markdown — L’essentiel

Markdown permet de mettre en forme du texte avec quelques caractères simples. Le fichier reste lisible sans logiciel particulier et porte généralement l’extension `.md`.

Le principe du cours : **ce que tu écris** apparaît dans un encadré, puis **ce que tu vois** apparaît juste en dessous. Le résultat exact dépend du lecteur et de son thème. Les exemples de chemins supposent que les fichiers indiqués existent.

## Table des matières

- [1. De quoi ai-je besoin ?](#1-de-quoi-ai-je-besoin-)
- [2. Les titres](#2-les-titres)
- [3. Les paragraphes et les retours à la ligne](#3-les-paragraphes-et-les-retours-à-la-ligne)
- [4. Mettre du texte en valeur](#4-mettre-du-texte-en-valeur)
- [5. Les listes](#5-les-listes)
- [6. Les liens et les images](#6-les-liens-et-les-images)
- [7. Les blocs de code](#7-les-blocs-de-code)
- [8. Les citations](#8-les-citations)
- [9. Les tableaux](#9-les-tableaux)
- [10. Les séparations et les caractères spéciaux](#10-les-séparations-et-les-caractères-spéciaux)
- [11. Les sauts de page pour un export PDF](#11-les-sauts-de-page-pour-un-export-pdf)
- [12. Exemple de document complet](#12-exemple-de-document-complet)
- [Créer une table des matières](#créer-une-table-des-matières)
- [13. Autres outils pour la présentation](#13-autres-outils-pour-la-présentation)
- [14. Bonnes habitudes](#14-bonnes-habitudes)
- [Petit exercice](#petit-exercice)
- [Références pour aller plus loin](#références-pour-aller-plus-loin)
- [PDF sombre avec VS Code et Markdown PDF](#pdf-sombre-avec-vs-code-et-markdown-pdf)

<div style="break-before: page; page-break-before: always;"></div>


## 1. De quoi ai-je besoin ?

Il faut un **éditeur de texte**, un fichier enregistré avec l’extension **`.md`**, et un aperçu pour voir le résultat mis en forme. Il n’est pas nécessaire de connaître HTML ou de programmer.

Voici l’organisation du cours lui-même, que tu peux reprendre pour tes documents :

```text
Cours_Markdown/
|-- .vscode/
|   `-- settings.json
|-- chapitres/
|   `-- introduction.md
|-- images/
|   `-- paysage.png
|-- cours_markdown.md
|-- cours_markdown.pdf
`-- sombre.css
```

Cette représentation s’appelle une **arborescence** : les branches indiquent ce qui est rangé à l’intérieur de chaque dossier.

| Élément | À quoi sert-il ? |
| --- | --- |
| `cours_markdown.md` | Le texte source du cours, à modifier dans VS Code |
| `cours_markdown.pdf` | Le résultat de l’export ; ce fichier est créé après la conversion |
| `images/paysage.png` | L’illustration utilisée dans les exemples |
| `chapitres/introduction.md` | Un autre document, utilisé pour montrer les liens entre fichiers |
| `sombre.css` | Les couleurs, les tableaux et les marges du PDF sombre |
| `.vscode/settings.json` | Les réglages de VS Code et de l’extension Markdown PDF pour ce dossier |

Le point au début de `.vscode` fait partie de son nom. Crée ce dossier à la racine de `Cours_Markdown`, puis un fichier `settings.json` à l’intérieur. Enregistre le CSS dans `sombre.css`, à côté du fichier `.md`.

Décompresse l’archive du cours avant de l’ouvrir dans VS Code. Le PDF sera généré à partir du Markdown : modifier le PDF ne met pas à jour le fichier source.

### Quel outil utiliser ?

| Outil | Usage | À savoir |
| --- | --- | --- |
| Un éditeur Markdown en ligne | Essayer dans le navigateur, sans installation | Les fonctions d’import d’images et d’export varient selon le site |
| Visual Studio Code | Organiser plusieurs fichiers, voir le résultat et exporter avec une extension | L’aperçu Markdown est intégré |
| ghostwriter | Écrire dans une interface sobre avec aperçu en direct | Logiciel libre ; les formats d’export dépendent des moteurs disponibles |

Un simple éditeur de texte suffit pour écrire le fichier, mais il n’offre pas forcément d’aperçu. Vérifie que le nom ne finit pas par `.md.txt` si ton système masque les extensions.

### Commencer avec VS Code

1. Ouvre le dossier de ton projet avec **Fichier → Ouvrir le dossier**.
2. Ouvre `cours_markdown.md`, ou crée un nouveau fichier `.md` pour ton propre document.
3. Écris ton texte dans ce fichier.
4. Sous Windows et Linux, appuie sur **Ctrl+K**, relâche les touches, puis appuie sur **V** pour afficher l’aperçu à côté du texte. Il s’agit de deux actions successives, pas de Ctrl+K puis Ctrl+V.
5. **Ctrl+Maj+V** ouvre également l’aperçu. Sur macOS, les raccourcis correspondants utilisent **Cmd** à la place de Ctrl.

Aucune extension n’est nécessaire pour cet aperçu. Dans la palette **Ctrl+Maj+P**, tu peux aussi chercher **Markdown: Open Preview to the Side**. Les intitulés peuvent être traduits selon la langue de l’interface.

### Exporter avec VS Code et Markdown PDF

1. Ouvre **le dossier `Cours_Markdown`** avec **Fichier → Ouvrir le dossier** pour que VS Code charge les réglages de `.vscode/settings.json`.
2. Ouvre le panneau **Extensions** avec **Ctrl+Maj+X**.
3. Vérifie que **Markdown PDF**, de **yzane**, identifiant `yzane.markdown-pdf`, est installée. Sinon, installe-la.
4. Prépare `sombre.css` et `.vscode/settings.json` en suivant l’annexe [PDF sombre avec VS Code et Markdown PDF](#pdf-sombre-avec-vs-code-et-markdown-pdf).
5. Enregistre les fichiers, puis ouvre `cours_markdown.md`.
6. Ouvre **Ctrl+Maj+P**, cherche **Markdown PDF: Export (pdf)** et lance la commande. Un clic droit dans l’éditeur donne aussi accès à l’export.
7. Ouvre `cours_markdown.pdf` créé à côté du document et vérifie les images, les liens, les tableaux et les sauts de page.

Le premier export peut prendre plus de temps pour préparer le moteur de rendu. L’aperçu **Ctrl+K puis V** et l’export Markdown PDF sont deux rendus distincts : le CSS d’export n’est pas automatiquement celui de l’aperçu intégré.

L’annexe fournit **le JSON complet et le CSS sombre utilisé pour ce cours**, avec les réglages qui évitent les bordures blanches autour des pages.

### Une extension facultative : Markdown All in One

L’extension **Markdown All in One**, de **Yu Zhang**, identifiant `yzhang.markdown-all-in-one`, aide à créer un sommaire, à mettre en forme le texte et à travailler sur les listes. Installe-la seulement si ces fonctions t’intéressent. Le chapitre sur la table des matières explique son utilisation.

### Écrire avec ghostwriter

Ouvre ou crée ton fichier `.md`, active l’aperçu HTML en direct et écris dans la zone de texte. Le panneau de plan facilite la navigation entre les titres et **F1** affiche une aide de syntaxe. Pour exporter, consulte les formats proposés par ton installation : certains nécessitent un moteur complémentaire tel que Pandoc. L’écriture et l’aperçu ne demandent pas de configurer tous les formats d’export.

### Exporter en PDF avec un site web

Tu peux convertir ton document Markdown en PDF depuis un navigateur, sans installer de logiciel.

Voici quelques solutions gratuites :

| Site | Pourquoi l’utiliser ? | À savoir |
| --- | --- | --- |
| [PDF24](https://tools.pdf24.org/fr/markdown-en-pdf) | Convertir simplement un fichier `.md` déjà rédigé | Gratuit, sans inscription et sans limite d’utilisation annoncée. |
| [APITemplate.io](https://apitemplate.io/pdf-tools/convert-markdown-to-pdf/) | Modifier le texte avec un aperçu et personnaliser le résultat | Convertisseur gratuit sans compte ni filigrane, limité à **10 documents par heure**. |
| [md-to-pdf](https://md-to-pdf.fly.dev/) | Ajuster la présentation avec du CSS et essayer différents moteurs de conversion | Interface simple, utilisable gratuitement ; la disponibilité du service n’est pas garantie. |
| [Markdown Preview Editor](https://mdprevieweditor.com/) | Ouverture d’un dossier ou dépôt du document avec ses images ; prise en charge des chemins relatifs | Impression du navigateur → **Enregistrer au format PDF** |
| [Image to Layers — Markdown to PDF](https://imagetolayers.org/markdown-to-pdf) | Bouton **Open .md and images** | **Save as PDF** |



#### Avec PDF24

1. Ouvre [le convertisseur Markdown en PDF](https://tools.pdf24.org/fr/markdown-en-pdf).
2. Clique sur **Choisir des fichiers** ou dépose ton fichier `.md` dans la zone prévue.
3. Clique sur **Convertir**.
4. Télécharge le PDF et vérifie son contenu. [PDF24](https://tools.pdf24.org/fr/markdown-en-pdf)

#### Avec APITemplate.io

1. Ouvre [le convertisseur](https://apitemplate.io/pdf-tools/convert-markdown-to-pdf/).
2. Colle ton texte Markdown ou importe ton fichier avec **Open .md file**.
3. Observe le résultat dans l’aperçu.
4. Choisis la police et le format du papier, par exemple **A4**.
5. Clique sur **Generate PDF**, puis télécharge le document.

L’onglet **Custom CSS** permet aussi de personnaliser la présentation : bordures des tableaux, couleurs ou espacement du texte. [apitemplate.io](https://apitemplate.io/pdf-tools/convert-markdown-to-pdf/)

#### Attention aux images locales

Importer le fichier `.md` ne transmet pas automatiquement le dossier `images` de ton ordinateur.

Par exemple :

```markdown
![Paysage](images/paysage.png)
```

Le site ne pourra pas nécessairement retrouver cette image. Il faut utiliser sa fonction d’import d’images, s’il en propose une, ou une adresse Internet directement accessible. APITemplate conseille de remplacer les chemins relatifs par des adresses complètes en `https://`. [apitemplate.io](https://apitemplate.io/pdf-tools/convert-markdown-to-pdf/)

Pour conserver facilement tes images locales, tu peux aussi exporter depuis un logiciel installé sur ton ordinateur.

#### Toujours vérifier le PDF obtenu

Selon le site et ses réglages, les bordures des tableaux, les polices, les marges et les sauts de page peuvent changer. Vérifie le **PDF téléchargé**, même si l’aperçu semblait correct.

## 2. Les titres

Ajoute un espace après les `#`. Plus il y a de `#`, plus le niveau du titre descend.

```markdown
# Titre du document
## Grande partie
### Sous-partie
#### Niveau supplémentaire
```

**Ce que tu vois :**

# Titre du document
## Grande partie
### Sous-partie
#### Niveau supplémentaire

En pratique, les trois premiers niveaux suffisent souvent. Garde une hiérarchie logique.

## 3. Les paragraphes et les retours à la ligne

Sépare deux paragraphes par une ligne vide :

```markdown
Voici un premier paragraphe.

Voici un deuxième paragraphe.
```

**Ce que tu vois :**

Voici un premier paragraphe.

Voici un deuxième paragraphe.

Un simple retour à la ligne dans le fichier ne crée pas toujours un retour à la ligne à l’affichage. Pour le forcer, termine la ligne par deux espaces, puis appuie sur Entrée. Les paragraphes séparés restent généralement plus lisibles.

## 4. Mettre du texte en valeur

| Syntaxe | Résultat |
| --- | --- |
| `**texte**` | **texte** |
| `*texte*` | *texte* |
| `***texte***` | ***texte*** |
| `~~texte~~` | ~~texte~~ |
| Un accent grave de chaque côté | `texte` |

Le texte entre accents graves s’affiche dans une police à largeur fixe. Il sert notamment à montrer une syntaxe exacte, comme `**mot en gras**`, ou un nom de fichier, comme `mon_cours.md`.

## 5. Les listes

### Liste à puces

```markdown
- Premier élément
- Deuxième élément
- Troisième élément
```

**Ce que tu vois :**

- Premier élément
- Deuxième élément
- Troisième élément

### Liste numérotée

```markdown
1. Ouvrir le fichier.
2. Modifier le contenu.
3. Enregistrer.
```

**Ce que tu vois :**

1. Ouvrir le fichier.
2. Modifier le contenu.
3. Enregistrer.

### Sous-liste

Indente les éléments de la sous-liste avec quatre espaces :

```markdown
- Matériel de dessin
    - Crayons
    - Feutres
- Papier
```

**Ce que tu vois :**

- Matériel de dessin
    - Crayons
    - Feutres
- Papier

### Liste de tâches

```markdown
- [x] Choisir le sujet
- [ ] Rédiger le texte
- [ ] Relire le document
```

**Ce que tu vois :**

- [x] Choisir le sujet
- [ ] Rédiger le texte
- [ ] Relire le document

`[x]` indique une tâche terminée ; `[ ]` indique une tâche à faire.

## 6. Les liens et les images

### Lien vers un site

```markdown
[Wikipédia](https://fr.wikipedia.org/)
```

**Ce que tu vois :**

[Wikipédia](https://fr.wikipedia.org/)

Le texte entre crochets est affiché ; l’adresse entre parenthèses est la destination.

### Lien vers un autre fichier

```markdown
[Lire le chapitre](chapitres/introduction.md)
```

**Ce que tu vois :** un lien intitulé « [Lire le chapitre](chapitres/introduction.md) ». Il ouvre le fichier indiqué, si ton lecteur autorise les liens locaux.

Ce chemin est relatif au fichier Markdown : ici, le chapitre se trouve dans le sous-dossier `chapitres`.

### Afficher une image

```markdown
![Paysage de montagne](images/paysage.png)
```

**Ce que tu vois :**

![Paysage de montagne](images/paysage.png)

Cette illustration d’exemple est fournie dans le dossier `images` de l’archive. Si tu ouvres le `.md` seul, l’image peut manquer.

La syntaxe ressemble à celle d’un lien, avec un `!` au début. Le texte entre crochets décrit l’image, notamment pour l’accessibilité et si elle ne se charge pas. Pour transmettre le document, conserve aussi les images et la même organisation des dossiers.

### Image, lien et petite vignette : quelle différence ?

Avec le `!`, le lecteur doit afficher l’image. Sans le `!`, il affiche un lien vers cette image :

```markdown
[Paysage de montagne](images/paysage.png)
```

**Ce que tu vois :** [Paysage de montagne](images/paysage.png). Un clic ouvre l’image si le lecteur autorise les liens locaux.

Le texte entre crochets est le **texte alternatif** dans la syntaxe d’image : il décrit son contenu pour les lecteurs d’écran et peut apparaître quand le fichier ne se charge pas. Une petite icône d’image cassée, accompagnée de ce texte, signale généralement un problème de chargement. Une vraie miniature peut aussi être une fonction de prévisualisation propre à l’éditeur.

Dans VS Code, une adresse commençant par `https://file+.vscode-resource.vscode-cdn.net/…` peut apparaître dans l’aperçu : c’est une adresse technique utilisée pour rendre accessible une ressource locale à cet aperçu. Elle ne signifie pas que ta photo est publiée sur un site public. Ne la recopie pas comme adresse de partage : conserve `images/paysage.png` dans le fichier Markdown.

On peut rendre l’image elle-même cliquable en combinant les deux syntaxes :

```markdown
[![Paysage de montagne](images/paysage.png)](images/paysage.png)
```

**Ce que tu vois :**

[![Paysage de montagne](images/paysage.png)](images/paysage.png)

Le lecteur affiche l’image ; un clic permet de l’ouvrir si cette action est prise en charge.

### Où faut-il ranger les images ?

Une image **n’a pas besoin d’être dans un autre dossier**. On utilise souvent un dossier `images` pour garder le document bien rangé. Ce nom n’est pas obligatoire : `photos` ou `illustrations` conviennent aussi.

Un fichier Markdown contient du texte. Quand tu écris `![Paysage](images/paysage.png)`, tu n’intègres pas les données de l’image dans le fichier : tu indiques **où le lecteur doit aller la chercher**.

L’arborescence du premier chapitre présente le dossier complet. Pour les images seules, on peut retenir cette organisation :

```text
Mon_projet/
|-- mon_projet.md
`-- images/
    |-- paysage.png
    `-- portrait.jpg
```

Dans `mon_projet.md`, écris :

```markdown
![Paysage](images/paysage.png)
```

**Ce que tu vois :**

![Paysage](images/paysage.png)

L’illustration `paysage.png` s’affiche dans le document. Le texte « Paysage » est une description de remplacement ; il ne crée pas automatiquement une légende visible sous l’image.

### Comprendre un chemin relatif

Le lecteur part du dossier où se trouve le fichier `.md`, puis suit les indications :

| Emplacement de l’image par rapport au document | Chemin à écrire |
| --- | --- |
| Dans le même dossier | `paysage.png` |
| Dans le sous-dossier `images` | `images/paysage.png` |
| Dans le dossier parent, un niveau au-dessus | `../paysage.png` |
| Dans le dossier `images` situé un niveau au-dessus | `../images/paysage.png` |

Le `/` sépare les dossiers. `../` signifie « remonter d’un dossier ». Dans les liens Markdown, utilise des `/`, y compris sous Windows.

Si l’image est à côté du document, le code devient simplement :

```markdown
![Paysage](paysage.png)
```

**Ce que tu vois :** la même image ; seul son emplacement de recherche change.

### Que faut-il envoyer avec le document ?

Envoie le dossier complet, avec le `.md` et ses images, par exemple dans une archive ZIP. Si tu envoies uniquement le `.md`, le destinataire ne récupère pas automatiquement les images de ton ordinateur.

Après un export PDF réussi, les images affichées sont normalement intégrées au PDF : son destinataire n’a plus besoin du dossier d’images pour le consulter.

### Si une image ne s’affiche pas

1. Vérifie que le fichier existe à l’emplacement indiqué.
2. Vérifie son nom et son extension : `photo.jpg` et `photo.png` sont deux noms différents.
3. Respecte les majuscules : selon l’environnement, `Photo.png` et `photo.png` peuvent désigner deux fichiers différents.
4. Évite les chemins propres à ton ordinateur comme `C:\Users\Harry\Pictures\photo.png`, qui ne fonctionneront pas chez quelqu’un d’autre.
5. Vérifie que l’éditeur autorise l’accès aux fichiers locaux. Certains sites demandent d’importer les images séparément.

Pour simplifier, préfère `paysage_montagne.png` à un nom contenant beaucoup d’espaces. Si le nom contient des espaces, tu peux entourer le chemin de chevrons :

```markdown
![Paysage](<images/paysage de montagne.png>)
```

**Ce que tu vois :** l’image dont le nom contient des espaces, si le lecteur prend en charge ce chemin et trouve le fichier.

![Paysage](<images/paysage de montagne.png>)

Une image peut aussi venir d’une adresse Internet, avec `https://…` à la place du chemin local. Elle dépend alors de la connexion et de la disponibilité du site qui l’héberge.

## 7. Les blocs de code

Entoure le code avec trois accents graves : ce caractère est appelé « backtick » et ne doit pas être confondu avec l’apostrophe.

On peut y placer un exemple de syntaxe sans qu’elle soit mise en forme :

````markdown
```markdown
**Ce texte montre la syntaxe du gras.**
```
````

Le mot après les trois premiers accents graves indique le langage et peut activer une coloration. Pour un extrait ordinaire, utilise `text` ou ne précise rien.

Pour afficher simplement du texte brut :

````markdown
```text
Titre : Carnet de voyage
Lieu  : Bordeaux
```
````

**Ce que tu vois pour le dernier exemple :**

```text
Titre : Carnet de voyage
Lieu  : Bordeaux
```

### Conserver la forme d’un dessin ASCII

Un dessin ASCII utilise des caractères pour représenter une forme. Pour conserver son alignement, place-le dans un bloc de texte : les espaces et les retours à la ligne sont préservés, et les caractères s’affichent normalement avec une largeur identique.

**Ce que tu écris :**

````markdown
```text
 __
( o>
///\
\V_/_
```
````

**Ce que tu vois :**

```text
 __
( o>
///\
\V_/_
```

**Sans bloc de texte :**

 __
( o>
///\
\V_/_

En dehors du bloc, les espaces peuvent être regroupés et les retours à la ligne ne sont pas forcément conservés. La police peut aussi donner des largeurs différentes aux caractères : le dessin risque donc d’être déformé.

On utilise ici `text`. Écrire `ascii` après les trois accents graves peut aussi fonctionner, mais ce nom n’est pas reconnu par tous les lecteurs. C’est le bloc lui-même qui préserve l’alignement.
Le contenu du bloc conserve ses espaces et ses retours à la ligne. Pour montrer un bloc de trois accents graves à l’intérieur d’un autre bloc, entoure l’ensemble avec quatre accents graves, comme dans le code source de ce cours.

## 8. Les citations

Place `>` au début de la ligne :

```markdown
> Une idée par paragraphe facilite la lecture.
```

Résultat :

> Une idée par paragraphe facilite la lecture.


## 9. Les tableaux

Utilise `|` pour séparer les colonnes. La ligne de tirets sous les en-têtes est nécessaire.

```markdown
| Activité | Jour | Durée |
| --- | --- | --- |
| Dessin | Lundi | 1 h |
| Lecture | Mardi | 30 min |
```

Résultat :

| Activité | Jour | Durée |
| --- | --- | --- |
| Dessin | Lundi | 1 h |
| Lecture | Mardi | 30 min |

Pour aligner une colonne, utilise `:---` à gauche, `:---:` au centre ou `---:` à droite dans la ligne de séparation.

### Aller à la ligne dans une cellule avec `<br>`

Dans un tableau, conserve chaque ligne du tableau sur une seule ligne dans le fichier. Pour afficher plusieurs lignes dans une cellule, ajoute `<br>` :

```markdown
| Projet | Étapes | Matériel |
| --- | --- | --- |
| Illustration | Croquis<br>Couleur | Crayon<br>Aquarelle |
```

Résultat, si le lecteur autorise cette balise HTML :

| Projet | Étapes | Matériel |
| --- | --- | --- |
| Illustration | Croquis<br>Couleur | Crayon<br>Aquarelle |

`<br>` est une balise HTML qui provoque un retour à la ligne. Ce n’est pas une syntaxe Markdown native : certains lecteurs la filtrent ou l’affichent comme du texte. Deux espaces en fin de ligne ne remplacent pas cette méthode dans un tableau.

### Mettre en forme le contenu d’une cellule

Tu peux utiliser du **gras**, de l’*italique*, du code en ligne et des liens dans les cellules :

```markdown
| Élément | Détails |
| --- | --- |
| **Thème** | *Voyage* |
| **Fichier** | `carnet.md` |
| **Ressource** | [Wikipédia](https://fr.wikipedia.org/) |
| **Étapes** | **Préparation** : choisir le sujet<br>**Rédaction** : écrire le texte |
```

**Ce que tu vois :**

| Élément | Détails |
| --- | --- |
| **Thème** | *Voyage* |
| **Fichier** | `carnet.md` |
| **Ressource** | [Wikipédia](https://fr.wikipedia.org/) |
| **Étapes** | **Préparation** : choisir le sujet<br>**Rédaction** : écrire le texte |

Pour présenter plusieurs points dans une cellule, tu peux utiliser des puces visuelles séparées par `<br>` :

```markdown
| Document | À vérifier |
| --- | --- |
| Dossier final | • Orthographe<br>• Images<br>• Mise en page |
```

**Ce que tu vois :**

| Document | À vérifier |
| --- | --- |
| Dossier final | • Orthographe<br>• Images<br>• Mise en page |

Ici, `•` est un simple caractère : il ne crée pas une véritable liste Markdown. Les listes à plusieurs niveaux et les blocs de code sont généralement plus faciles à lire en dehors des tableaux.

### Afficher une barre verticale dans une cellule

Le caractère `|` sépare les colonnes. Pour l’afficher comme du texte, écris `\|` :

```markdown
| Symbole | Signification |
| --- | --- |
| A \| B | A ou B |
```

**Ce que tu vois :**

| Symbole | Signification |
| --- | --- |
| A \| B | A ou B |

Dans les tableaux de type GitHub, cette protection est aussi nécessaire si la barre se trouve dans du code en ligne : `` `A \| B` ``.

### Exemple d’alignement

```markdown
| Article | Disponible | Quantité |
| :--- | :---: | ---: |
| Carnet | Oui | 4 |
| Crayon | Oui | 16 |
```

**Ce que tu vois :**

| Article | Disponible | Quantité |
| :--- | :---: | ---: |
| Carnet | Oui | 4 |
| Crayon | Oui | 16 |

La première colonne est alignée à gauche, la deuxième au centre et la troisième à droite. L’alignement à droite est pratique pour les nombres.

### Les bordures dépendent du logiciel

Les barres `|` servent à délimiter les colonnes dans le code ; elles ne garantissent pas des traits verticaux visibles dans le résultat. Selon le logiciel qui transforme le Markdown en PDF et le thème choisi, le tableau peut avoir toutes ses bordures, uniquement des lignes horizontales, des traits très discrets ou aucune ligne visible. Son contenu reste organisé en colonnes.

Le tableau affiché dans ce cours est donc un exemple du rendu de ton lecteur, pas une garantie du résultat dans tous les PDF. Pour changer l’épaisseur ou la couleur des traits, utilise les réglages de l’outil d’export ou sa feuille de style, quand cette possibilité existe.

### Limites à connaître

- Les tableaux Markdown classiques ne proposent pas de fusion de cellules (`colspan` ou `rowspan`).
- Le nombre de tirets ne fixe pas la largeur des colonnes : `---` et `----------` ne donnent pas une largeur différente.
- La largeur et les retours automatiques dépendent du lecteur et de la taille de l’écran.
- Des tableaux HTML permettent parfois davantage de mise en forme, mais leur prise en charge varie selon le logiciel.

## 10. Les séparations et les caractères spéciaux

Trois tirets seuls sur une ligne créent une séparation. Laisse une ligne vide avant et après :

```markdown
Premier paragraphe.

---

Autre partie.
```

**Ce que tu vois :**

Premier paragraphe.

---

Autre partie.

Pour afficher un caractère de mise en forme sans l’activer, place une barre oblique inverse devant :

```markdown
\*Ce texte garde ses astérisques.\*
```

Résultat : \*Ce texte garde ses astérisques.\*

## 11. Les sauts de page pour un export PDF

Markdown ne possède pas de syntaxe universelle pour imposer un saut de page. Si l’outil d’export accepte le HTML et les styles CSS, on peut utiliser :

```html
<div style="break-before: page; page-break-before: always;"></div>
```

Place cette ligne avant la partie qui doit commencer sur une nouvelle page, avec une ligne vide avant et après :

```markdown
## Première partie

Contenu de la première partie.

<div style="break-before: page; page-break-before: always;"></div>

## Deuxième partie

Cette partie doit commencer sur une nouvelle page dans le PDF.
```

- `break-before: page;` demande un saut de page avant l’élément lors de la pagination.
- `page-break-before: always;` est l’ancienne propriété, conservée ici pour les outils qui la reconnaissent.
- La balise doit être placée directement dans le document : les blocs ci-dessus servent seulement à montrer la syntaxe.

Ce saut peut ne pas être visible dans l’aperçu à l’écran. Vérifie le PDF exporté : certains outils suppriment le HTML, ignorent les styles ou utilisent un autre moteur de conversion.

Une séparation `---` trace une ligne horizontale ; elle n’impose pas de saut de page.

### Pourquoi les tableaux changent-ils selon l’export ?

Markdown décrit les colonnes et le contenu du tableau. Les bordures, les couleurs, les marges et la police dépendent du thème ou de la feuille de style de l’outil d’export. Le même fichier peut donc produire des tableaux avec des bordures complètes, des lignes horizontales uniquement, ou aucune bordure.

Pour obtenir un résultat régulier, conserve le même outil d’export et le même thème. Ajouter des tirets dans la ligne de séparation ne crée pas de bordures supplémentaires dans le PDF.

## 12. Exemple de document complet

Copie cet exemple dans un fichier nommé `mon_projet.md` :

````markdown
# Carnet de voyage

## Présentation

Ce document rassemble les **préparatifs** et les idées pour un voyage.

## Programme

| Jour | Activités | Durée prévue |
| :--- | :--- | ---: |
| Samedi | Musée<br>Promenade | 3 h |
| Dimanche | Marché<br>Visite du centre | 2 h |

## Préparation

1. Choisir les dates.
2. Réserver le logement.
3. Préparer les affaires.

## Suivi

- [x] Destination choisie
- [ ] Réservation terminée

> Garder du temps pour les imprévus.

<div style="break-before: page; page-break-before: always;"></div>

## Inspirations

![Paysage de montagne](images/paysage.png)

[Wikipédia](https://fr.wikipedia.org/)
````

## Créer une table des matières

Une table des matières, ou sommaire, est une liste de liens vers les titres du document. La table au début de ce cours utilise ce principe. Markdown ne définit pas de commande universelle qui génère un sommaire automatiquement.

### Construire le sommaire à la main

1. Organise le document avec des titres `#`, `##`, puis `###`.
2. Écris une liste de liens au début.
3. Pour chaque lien, indique une destination commençant par `#`, suivie de l’identifiant du titre, appelé **ancre**.

**Ce que tu écris pour le sommaire :**

```markdown
- [Présentation](#présentation)
- [Programme](#programme)
    - [Samedi](#samedi)
```

**Ce que tu vois :**

- [Présentation](#présentation)
- [Programme](#programme)
    - [Samedi](#samedi)

Ces liens supposent que le document contient les titres correspondants, par exemple :

```markdown
## Présentation

## Programme

### Samedi
```

Les sous-listes représentent ici les sous-parties. Un titre `## Programme` donne généralement l’ancre `#programme`. Pour `## Mon programme`, elle devient généralement `#mon-programme` : minuscules et espaces remplacés par des tirets. Les accents, la ponctuation, la numérotation et les titres identiques demandent plus d’attention, car les lecteurs peuvent appliquer des règles différentes.

Dans VS Code, tu peux saisir `[Programme](#` et utiliser les suggestions de titres pour obtenir une destination adaptée. Si ton éditeur propose « Copier le lien vers le titre », utilise cette fonction. Vérifie les liens après un changement de titre et dans le PDF final.

### Générer le sommaire dans VS Code

Après avoir installé **Markdown All in One** :

1. Place le curseur à l’endroit où le sommaire doit apparaître.
2. Ouvre la palette **Ctrl+Maj+P**.
3. Lance **Markdown All in One: Create Table of Contents**.
4. Pour le recalculer après modification, lance **Markdown All in One: Update Table of Contents**. La mise à jour à l’enregistrement peut aussi être configurée.

L’extension écrit une liste de liens dans le fichier : le sommaire reste donc lisible sans elle. Si elle inclut aussi les titres de démonstration de ce cours, c’est normal : un titre affiché comme exemple reste un vrai titre pour le générateur. Dans tes propres documents, réserve les vrais titres à la structure du contenu.

Un sommaire Markdown pointe vers des parties, pas vers des numéros de page fixes. Les numéros de page dépendent de la mise en page finale ; leur génération relève de l’outil d’export.

## 13. Autres outils pour la présentation

### Ajouter une légende sous une image

Markdown ne définit pas de légende d’image universelle. Une solution simple consiste à écrire un paragraphe en italique juste en dessous :

```markdown
![Paysage](images/paysage.png)

*Figure 1 — Paysage observé pendant le voyage.*
```

**Ce que tu vois :** l’image, puis cette ligne en italique :

![Paysage](images/paysage.png)

*Figure 1 — Paysage observé pendant le voyage.*

### Ajuster la taille d’une image avec du HTML

La syntaxe standard `![description](chemin)` ne permet pas de fixer la largeur. Dans un lecteur qui accepte le HTML, on peut écrire :

```html
<img src="images/paysage.png" alt="Paysage de montagne" width="300">
```

**Ce que tu vois :** l’image avec une largeur demandée de 300 pixels ; sa hauteur s’adapte normalement pour garder les proportions. Le thème peut imposer d’autres limites. Ne fixe pas une hauteur différente sans raison, pour éviter de déformer l’image.
<img src="images/paysage.png" alt="Paysage de montagne" width="300">

### Centrer un texte avec du HTML et du CSS

Le HTML décrit un élément ; le CSS règle son apparence. Ces options sont un complément dépendant du logiciel, pas du Markdown universel.

```html
<p style="text-align: center;">Carnet de voyage</p>
```

**Ce que tu vois, si les styles sont autorisés :** « Carnet de voyage » centré sur sa ligne. Si le style est filtré, le texte peut rester aligné à gauche.

<p style="text-align: center;">Carnet de voyage</p>

Le même principe permet de colorer un mot :

```html
<span style="color: #a00000;">À relire</span>
```

**Ce que tu vois, si les styles sont autorisés :** « À relire » en rouge foncé. Ne fais pas reposer une information uniquement sur la couleur : elle peut disparaître à l’impression en noir et blanc.

<span style="color: #a00000;">À relire</span>

### Créer un lien vers une partie du document

De nombreux lecteurs génèrent une ancre à partir du titre :

```markdown
[Aller au programme](#programme)

## Programme

Les activités prévues pour le séjour.
```

**Ce que tu vois :** un lien « Aller au programme » et un titre « Programme ». Dans un lecteur compatible, cliquer sur le lien amène à ce titre.

[Aller au programme exemple](#programme_exemple)

### Programme_exemple

Les activités prévues pour le séjour.

<br>

Pour des titres avec accents, ponctuation ou doublons, les règles de génération peuvent varier. Utilise la fonction de copie du lien vers le titre si ton éditeur en propose une. Ces liens permettent aussi de composer un sommaire manuel.

<br>



### Éviter les mauvaises surprises visuelles

| Besoin | Solution habituelle | Limite |
| --- | --- | --- |
| Espacer les paragraphes | Une ligne vide entre eux | Plusieurs lignes vides ne créent généralement pas davantage d’espace |
| Aller à la ligne dans une cellule | `<br>` | Le HTML doit être accepté |
| Choisir police, marges et couleurs du document | Thème ou réglages d’export | Pas de réglage Markdown universel |
| Régler la taille d’une image | HTML ou option propre à l’éditeur | Compatibilité à vérifier |
| Commencer une nouvelle page | HTML/CSS présenté plus haut | À vérifier dans le PDF final |
| Obtenir des colonnes de texte | Mise en page propre à l’outil ou CSS | Pas de syntaxe Markdown standard |

N’utilise pas des séries d’espaces pour aligner du texte : ils sont souvent regroupés à l’affichage. Les tableaux conviennent aux données ; pour une mise en page précise de type affiche ou magazine, il faut passer par les outils de mise en page de l’éditeur ou par une feuille de style.

## 14. Bonnes habitudes

- Laisse une ligne vide autour des titres, listes, tableaux et blocs de code.
- Utilise des titres courts et une hiérarchie cohérente.
- Réserve les blocs de code au code, aux configurations ou au texte brut.
- Pour les fichiers liés et les images, préfère des noms simples comme `paysage_montagne.png`.
- Vérifie le résultat dans l’aperçu de ton éditeur.

Les titres, listes, liens et citations sont largement pris en charge. Les tableaux, cases à cocher et textes barrés sont des extensions courantes, notamment sur GitHub ; leur rendu dépend du logiciel utilisé. Obsidian ajoute aussi ses propres syntaxes, comme `[[une note]]`, qui ne sont pas universelles.

## Petit exercice

Crée un fichier `mon_projet.md` contenant :

1. Un titre principal « Mon projet ».
2. Un paragraphe avec un mot en gras.
3. Une liste de trois éléments nécessaires à ton projet.
4. Un tableau avec leurs noms et quantités, dont une cellule contenant `<br>`.
5. Une case à cocher « Relecture terminée ».
6. Un lien vers un site de ton choix.
7. Un saut de page avant une deuxième partie, si ton outil d’export le prend en charge.


## Références pour aller plus loin

- [Syntaxe originale de Markdown](https://daringfireball.net/projects/markdown/syntax) : syntaxe de base, liens et images.
- [Spécification GitHub Flavored Markdown](https://github.github.com/gfm/) : tableaux, caractères protégés et extensions.
- [MDN — break-before](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/break-before) : fonctionnement des sauts de page en CSS.

- [VS Code — Markdown et aperçu](https://code.visualstudio.com/docs/languages/markdown).
- [Markdown PDF — documentation de l’extension](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf).
- [Markdown All in One — documentation](https://github.com/yzhang-gh/vscode-markdown).
- [ghostwriter — site officiel](https://ghostwriter.kde.org/).


<div style="break-before: page; page-break-before: always;"></div>

## PDF sombre avec VS Code et Markdown PDF

Cette annexe explique comment reproduire la présentation sombre du cours. Le **Markdown** contient le texte et sa structure, le **CSS** règle son apparence et le **JSON** indique à l’extension les réglages à utiliser.

### 1. Préparer les fichiers

Ouvre le dossier complet dans VS Code. Voici l’organisation attendue :

```text
Cours_Markdown/
|-- .vscode/
|   `-- settings.json
|-- chapitres/
|   `-- introduction.md
|-- images/
|   `-- paysage.png
|-- cours_markdown.md
|-- cours_markdown.pdf
`-- sombre.css
```

Le PDF apparaît après l’export. Le dossier `images` et le dossier `chapitres` servent aux exemples du cours ; ils ne sont pas indispensables pour un document qui n’en utilise pas.

### 2. Configurer `.vscode/settings.json`

Crée `.vscode/settings.json` et colle le contenu suivant. Si ce fichier contient déjà des réglages, ajoute ces propriétés dans l’objet existant, sans créer une deuxième paire d’accolades.

```json
{
  "markdown-pdf.styles": [
    "sombre.css"
  ],
  "markdown-pdf.stylesRelativePathFile": true,
  "markdown-pdf.includeDefaultStyles": true,
  "markdown-pdf.printBackground": true,
  "markdown-pdf.highlight": true,
  "markdown-pdf.highlightStyle": "monokai.css",
  "markdown-pdf.displayHeaderFooter": false,
  "markdown-pdf.margin.top": "0mm",
  "markdown-pdf.margin.bottom": "0mm",
  "markdown-pdf.margin.left": "0mm",
  "markdown-pdf.margin.right": "0mm"
}
```

En JSON, une virgule sépare deux propriétés. Il n’y a pas de virgule après la dernière propriété. Copie uniquement le contenu du bloc, sans les trois accents graves.

| Réglage | Effet |
| --- | --- |
| `styles` | Charge le fichier `sombre.css` |
| `stylesRelativePathFile: true` | Cherche ce CSS à côté du fichier Markdown exporté |
| `includeDefaultStyles: true` | Conserve les styles de base de l’extension |
| `printBackground: true` | Inclut les fonds colorés dans le PDF |
| `highlight: true` | Active la coloration des blocs de code |
| `highlightStyle: "monokai.css"` | Choisit un thème de coloration adapté au fond sombre |
| `displayHeaderFooter: false` | Retire les en-têtes et pieds de page automatiques |
| Les quatre marges à `0mm` | Laisse le CSS gérer les marges de la page |

Ces paramètres s’appliquent aux exports de ce dossier. Si tu ranges un autre document `.md` dans un sous-dossier, adapte le chemin du CSS : avec cette configuration, il est calculé à partir de ce document.

### 3. Créer `sombre.css`

Dans `sombre.css`, colle **uniquement le CSS ci-dessous**, sans les lignes contenant les trois accents graves. Il s’agit du style utilisé pour ce cours.

```css
/* Fond et texte */
html,
body {
  background: #181a1f !important;
  color: #e8eaf0 !important;
}

body {
  font-family: Arial, sans-serif;
  line-height: 1.65;
}

/* Titres */
h1, h2, h3, h4, h5, h6 {
  color: #ffffff;
  break-after: avoid;
}

h1, h2 {
  border-bottom: 1px solid #596170;
  padding-bottom: 0.3em;
}

/* Liens */
a {
  color: #9ec5ff;
}

/* Tableaux */
table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #687386 !important;
  padding: 8px 12px;
}

th {
  background: #303641 !important;
  color: #ffffff;
}

td {
  background: #20242c !important;
}

tbody tr:nth-child(even) td {
  background: #282d36 !important;
}

/* Code en ligne */
:not(pre) > code {
  color: #ffe0a6;
  background: #303641;
  padding: 0.15em 0.35em;
  border-radius: 4px;
}

/* Blocs : conserver la coloration du thème */
pre {
  background: #272822 !important;
  border: 1px solid #596170;
  border-radius: 6px;
  padding: 14px;
}

pre code {
  color: #f8f8f2;
  background: transparent;
}

/* Citations */
blockquote {
  color: #cbd5e1;
  background: #252b35;
  border-left: 4px solid #9ec5ff;
  padding: 0.6em 1em;
}

/* Images et séparations */
img {
  max-width: 100%;
  height: auto;
}

hr {
  border: 0;
  border-top: 1px solid #596170;
}

/* Conserver les couleurs à l’impression */
* {
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
}

/* Fond sombre et marges intérieures sur chaque page */
@page {
  margin: 15mm;
  background: #181a1f;
}

html,
body {
  margin: 0 !important;
}

body {
  padding: 0 !important;
}
```

Le bloc `@page` demande un fond sombre et une marge intérieure de **15 mm** sur chaque page. Les marges de l’extension restent à zéro pour laisser cette mise en page au CSS. Les règles `padding: 0` et `margin: 0` retirent les espacements supplémentaires du document.

La coloration des blocs vient du thème **Monokai** : le CSS ne force pas tous les éléments de code à la même couleur. Il règle seulement la couleur de base, le fond et les bordures.

### 4. Générer et vérifier le PDF

1. Enregistre `settings.json`, `sombre.css` et `cours_markdown.md`.
2. Sélectionne l’onglet `cours_markdown.md`.
3. Ouvre **Ctrl+Maj+P**.
4. Lance **Markdown PDF: Export (pdf)**.
5. Ouvre le PDF produit et teste un lien web ainsi qu’un lien du sommaire.

Pour modifier le texte, reviens dans le `.md`. Pour changer les couleurs, modifie le `.css`. Dans les deux cas, relance l’export : le PDF existant ne se met pas à jour tout seul.

### Si le résultat ne correspond pas

- **Le CSS semble ignoré :** vérifie son nom, son emplacement et l’ouverture du dossier complet dans VS Code.
- **Des marges restent blanches :** vérifie les quatre marges à `0mm`, le bloc `@page` et `printBackground: true`.
- **Les blocs de code n’ont pas de couleurs :** vérifie `highlight: true`, le thème et le nom du langage après les accents graves, par exemple `markdown` ou `css`.
- **L’aperçu reste différent :** c’est possible, car le réglage `markdown-pdf.styles` concerne l’export de l’extension.
- **Un lien du sommaire ne fonctionne pas :** vérifie l’ancre, notamment après un renommage de titre. Les liens vers un autre `.md` restent des liens vers un fichier externe, pas des liens vers une page du PDF.

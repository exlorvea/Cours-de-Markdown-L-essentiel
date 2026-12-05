# Cours de Markdown — L’essentiel

Un cours de Markdown en français, accessible aux débutants, avec des exemples de syntaxe suivis de leur résultat visuel.

Parti pour quelques explications sur les bases, terminé avec une trentaine de pages et un thème sombre pour l’export PDF.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![GitHub Release](https://img.shields.io/github/v/release/exlorvea/Cours-de-Markdown-L-essentiel)
![Langue](https://img.shields.io/badge/langue-français-blue)
![Licence](https://img.shields.io/badge/licence-CC_BY--SA_4.0-lightgrey)
![Format](https://img.shields.io/badge/formats-Markdown%20%2F%20PDF-orange)
![Thème](https://img.shields.io/badge/thème-sombre-181a1f)
![Éditeur](https://img.shields.io/badge/éditeur-VS_Code-007ACC)

## Au programme

- Titres, paragraphes et mise en forme du texte.
- Listes, citations et blocs de code.
- Liens, images et chemins relatifs.
- Tableaux et retours à la ligne dans les cellules.
- Dessins ASCII et conservation de leur alignement.
- Sommaire cliquable et sauts de page.
- Utilisation de VS Code et de l’extension Markdown PDF.
- Configuration d’un export PDF sombre avec JSON et CSS.

## Consulter le cours

- [Lire le cours en Markdown](cours_markdown.md)
- [Télécharger le PDF](cours_markdown.pdf)
- [Voir le CSS sombre](sombre.css)

Pour télécharger tout le dossier, utilise **Code → Download ZIP**, puis décompresse l’archive.

## Organisation du dépôt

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
|-- sombre.css
|-- LICENSE
`-- README.md
```

Le fichier Markdown contient le cours. Le dossier `images` fournit les illustrations, et `chapitres` sert aux exemples de liens entre documents.

Le fichier `sombre.css` définit la présentation du PDF. Les paramètres de l’extension sont dans `.vscode/settings.json`.

## Exporter le PDF

1. Ouvre le dossier complet dans **Visual Studio Code**.
2. Installe l’extension **Markdown PDF**, de **yzane** (`yzane.markdown-pdf`).
3. Ouvre `cours_markdown.md`.
4. Appuie sur **Ctrl+Maj+P**.
5. Lance **Markdown PDF: Export (pdf)**.

L’export utilise les réglages et le CSS fournis dans le dépôt.

Pour afficher l’aperçu Markdown à côté du texte, appuie sur **Ctrl+K**, relâche les touches, puis appuie sur **V**. Cet aperçu peut différer du PDF exporté.

## Corrections et contributions

Une erreur, une explication peu claire ou une idée d’amélioration ? Tu peux ouvrir une **issue** ou proposer une **pull request**.

L’objectif est de garder un cours compréhensible sans connaissances préalables en HTML ou en programmation.

## Licence

Ce cours est distribué sous licence
[Creative Commons Attribution — Partage dans les mêmes conditions 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/deed.fr).

Tu peux le partager et l’adapter, y compris commercialement, à condition de créditer l’auteur, d’indiquer les modifications et de partager les adaptations sous la même licence ou une licence compatible.

Voir le fichier [LICENSE](LICENSE).

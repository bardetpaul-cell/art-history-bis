# Archives visuelles

Mini-site autonome qui affiche une collection d’images en couches 3D : chaque couche correspond à une année et les œuvres y sont regroupées par artiste. Les artistes sont rangés alphabétiquement sur l’axe horizontal ; les œuvres d’un même artiste sont disposées en grille.

## Organisation

```text
archives-visuelles/
├── index.html
├── data/
│   └── classe.json
└── images/
    └── vos-images.jpg
```

## Ajouter les œuvres

Copiez les images dans `images/`, puis renseignez `data/classe.json`. Le nom dans `file` doit correspondre exactement au nom de l’image.

```json
[
  {
    "file": "photo-expo.jpg",
    "artist": "Camille Martin",
    "title": "Installation",
    "year": 2022,
    "description": "Texte facultatif"
  }
]
```

Le JSON est une liste d’œuvres. Les colonnes de tableur conseillées sont `file`, `artist`, `title`, `year` et `description`. Exportez ou convertissez le tableur en JSON en respectant ces noms de champs.

## Ouvrir le projet

Comme les données sont chargées avec `fetch`, ouvrez le dossier via un serveur web local, pas en ouvrant directement `index.html`.

- Avec VS Code : installez/ouvrez Live Server, puis choisissez **Open with Live Server** sur `index.html`.
- Ou avec Python : depuis le dossier du projet, lancez `python3 -m http.server 8000`, puis ouvrez `http://localhost:8000`.

Glissez dans la scène pour vous déplacer et utilisez la molette pour parcourir les années dans l’ordre chronologique. Le défilement s’arrête à la dernière date ; chaque œuvre n’est affichée qu’une fois. Cliquez sur une œuvre pour afficher ses informations. Les données sans artiste ou sans année apparaissent dans les groupes « Artiste non renseigné » ou « Sans année ».

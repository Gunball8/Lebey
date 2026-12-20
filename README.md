# Carnet de tables — Paris

Carte interactive des bistrots et restaurants parisiens distingués aux palmarès Lebey : trouver une table, voir pourquoi elle est distinguée, s'y rendre.
Une seule page statique, pensée d'abord pour le téléphone.

> **Projet personnel et indépendant.** Cette page n'est ni éditée, ni validée, ni sponsorisée par le Guide Lebey ou ses éditeurs.
> Elle n'en reprend ni les textes, ni les notes, ni le logo, ni la charte graphique : nom, couleurs et mise en page sont propres à ce projet.

## Ce que montre la carte

88 adresses situées dans Paris intra-muros, réparties en trois familles :

| Famille | Nombre | Contenu |
|---|---|---|
| Prix & coups de cœur | 37 | meilleur bistrot de l'année, meilleures créations culinaires, coups de cœur, lauréats de l'édition 2027 |
| Grandes tables | 16 | palmarès 2024 des restaurants parisiens |
| Bistrots | 43 | palmarès 2024 des bistrots parisiens |

Une adresse peut appartenir à plusieurs familles. Chaque fiche donne l'adresse, la personne citée et la liste datée des distinctions.

**Ce n'est pas la sélection complète du guide** (210 adresses dans l'édition 2027, vendue par l'éditeur) : seules figurent ici les distinctions rendues publiques dans la presse.

## Fonctions

- Un filtre de budget à quatre tranches, pour un dîner par personne hors boissons : € moins de 40 €, €€ 40 à 65 €, €€€ 65 à 110 €, €€€€ plus de 110 €. On en choisit une ou plusieurs ; aucune tranche choisie affiche tout. Le choix est mémorisé.
- Un interrupteur « Primés » pour ne garder que les adresses ayant reçu un prix ou un coup de cœur.
- « Près de moi » : centre la carte et trie la liste du plus proche au plus loin.
- Fiche de chaque adresse : genre, budget, distinctions datées, distance à pied, bouton « Itinéraire » (Google Maps) et trois tables voisines.
- « Mon carnet » : les tables à essayer, gardées sur l'appareil.
- Arrondissement et recherche par nom dans l'onglet « Adresses ».
- Import d'une sélection personnelle, gardée sur l'appareil.

Couleurs des points : moutarde pour une adresse primée, bleu pour un bistrot, ardoise pour un restaurant.

## Budgets

Chaque adresse porte une tranche `b` (1 à 4) et, quand il existe, un relevé `bn` (« carte 45 à 65 € »).
Règle : premier menu du soir ; à défaut, milieu de la fourchette à la carte.

- 36 adresses ont un prix relevé (Time Out, LesRestos.com, Pudlo, Le Fooding).
- 19 tables de haute gastronomie sont classées €€€€ sans relevé chiffré.
- 33 adresses n'ont pas de budget : elles s'affichent sans filtre de budget et sont masquées dès qu'une tranche est choisie.

Les relevés sont de dates variables, certains anciens : ils situent une adresse dans une tranche et ne remplacent pas la carte du jour.

## Ma sélection (adresses privées)

« À propos » → « Importer un fichier d'adresses » charge un fichier JSON d'adresses personnelles. Elles sont enregistrées dans le navigateur de l'appareil (`localStorage`), s'affichent dans une quatrième famille « Ma sélection » et ne sont ni publiées ni envoyées. « Supprimer ma sélection » les efface. Aucune donnée personnelle ne se trouve dans ce dépôt.

Format attendu, un tableau d'objets :

```json
[{ "name": "Nom", "addr": "1 rue Exemple", "arr": 11, "lat": 48.86, "lon": 2.37,
   "type": "bistrot", "note": "texte court", "url": "https://…" }]
```

`name`, `lat` et `lon` sont obligatoires. Une adresse portant le même nom qu'une adresse publique est ignorée.

## Design

Identité propre au projet, tirée du vocabulaire de la rue parisienne : bleu émail et cadre vert des plaques de rue, zinc du comptoir, moutarde pour les prix. Une seule famille de caractères, Bricolage Grotesque. La fiche d'une adresse prend la forme d'une plaque de rue ; c'est le seul élément appuyé, le reste est tenu par des filets.

## Sources des distinctions

- L'Hôtellerie Restauration — palmarès 2023 et 2024 (restaurants, bistrots, coups de cœur), meilleures créations culinaires 2023 et 2024, meilleur dessert 2022, meilleur bistrot 2021.
- Au cœur du CHR — lauréats 2023 ; « Le Guide Lebey 2027 distingue sept lauréats ».
- Saveurs, CNews — meilleur bistrot de Paris 2025.
- LesRestos.com — meilleur bistrot 2024, meilleur bistrot 2017.

Les adresses postales ont été recoupées avec OpenStreetMap, la Base Adresse Nationale et, pour quelques tables, les fiches publiques des établissements.

## Limites à connaître

- Les palmarès sont datés (2017 à l'édition 2027). Une adresse a pu changer de chef, déménager ou fermer : **vérifier avant de se déplacer**.
- Quatre adresses signalées fermées n'apparaissent pas : L'Aube, Polissons, Hémicycle, Capitaine.
- Arrondissements corrigés par rapport à certains articles : Tosca (8e), Habile (10e), 975 (désormais 185 rue Marcadet, 18e).
- Les distances à pied sont des estimations : vol d'oiseau majoré de 30 %, à 4,8 km/h.
- Le genre (bistrot ou restaurant) suit le palmarès quand il existe ; pour les adresses seulement primées, il a été attribué à la main.

## Fichiers

```
index.html        page, styles et logique
data/places.js    les 88 adresses (nom, arrondissement, adresse, coordonnées, distinctions)
```

Pour ajouter une adresse, ajouter un objet dans `data/places.js` :

```js
{ "id": "mon-adresse", "name": "Mon adresse", "arr": 11, "addr": "1 rue Exemple",
  "lat": 48.86, "lon": 2.37, "type": "bistrot", "tags": ["prix"],
  "who": null, "dist": [["2026", "Intitulé de la distinction"]] }
```

`tags` accepte `prix`, `table`, `bistrot`.

## Mise en ligne

La page est statique : GitHub Pages suffit (Settings → Pages → Deploy from a branch → `main` / racine).
En local : `python3 -m http.server` dans le dossier, puis ouvrir `http://localhost:8000`.

## Crédits

Fond de carte © contributeurs OpenStreetMap (ODbL). Carte : Leaflet.
Adresses : Base Adresse Nationale (Licence Ouverte). Police : Bricolage Grotesque (SIL OFL).

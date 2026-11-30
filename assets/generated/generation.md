# Prompts de génération des fonds — Gemini

Ce fichier remplace le bouton « Prompt fond » (supprimé de `index.html`).
Pour chaque slide : copier **tout le bloc** (sujet + style), le coller dans
Gemini, puis enregistrer l'image sous le **nom indiqué**, dans ce dossier
`assets/generated/`.

## Mode d'emploi

1. Copier le bloc de la slide voulue (Ctrl+C sur le bloc entier).
2. Coller dans Gemini (mode image), générer.
3. Télécharger, puis **renommer** en `bg_chN_sNN.jpg` (attention : Gemini sort
   parfois `.jpe` → renommer en `.jpg`, c'est le même format).
4. Déposer le fichier ici (`assets/generated/`).
5. Prévenir l'agent : il associe les images aux slides (`CUSTOM_SLIDE_BG` dans
   `update/_tools/build_backgrounds.py`) et contrôle le rendu.

**Réglages** : format 16:9, la plus grande résolution disponible ; pas de texte
souhaité (Gemini en ajoute parfois un peu sur les écrans, ce n'est pas grave :
il est atténué par le voile).

- Fait : slides **41 → 79** (32 images générées et associées au diaporama).
  - 41–52 : 12 images (1er lot).
  - 53, 54, 55, 61 → 68, 71 → 79 : 20 images (2ᵉ lot).
- 56–60 ont déjà un fond IA ; 69–70 sont des quiz (pas de fond sur mesure).

---

# Chapitre 2 — faites (41 → 52)

### Slide 41 — Plan de Charge

`assets/generated/bg_ch2_s41.jpg`

```text
Atelier de mécanique moderne la nuit, vue large : plusieurs machines-outils CNC alignées et, au-dessus d'elles, de grands écrans de supervision affichant des histogrammes de charge (barres orange et rouges) et une ligne de capacité. Pièces usinées et établis au premier plan, sujet principal décalé à droite.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 42 — Plan de Charge (2)

`assets/generated/bg_ch2_s42.jpg`

```text
Salle de supervision de production plongée dans la pénombre : un grand mur d'écrans montre un schéma de flux « entrées → calcul → sorties » avec des flèches lumineuses et des listes d'ordres de fabrication ; au premier plan, un convoyeur et des bacs de pièces, baie vitrée sur un atelier sombre.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 43 — Plan de Charge (3)

`assets/generated/bg_ch2_s43.jpg`

```text
Grand écran industriel dans un atelier noir : histogramme charge/capacité avec des barres orange (charge) et des lignes pointillées (capacité), léger dégradé vers le bas de l'image ; machines CNC en silhouette au second plan, reflets sur le sol.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 44 — Équilibre charge / capacité

`assets/generated/bg_ch2_s44.jpg`

```text
Atelier symétrique vu depuis l'allée centrale : deux lignes de machines identiques de part et d'autre, éclairage équilibré, écran de contrôle affichant des jauges de charge au maximum ; impression d'équilibre et de maîtrise.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 45 — Ordonnancement

`assets/generated/bg_ch2_s45.jpg`

```text
Poste de travail d'ordonnancement : écran tactile incliné affichant une liste priorisée de lots de fabrication avec des pastilles de couleur, machine CNC au premier plan, pièces numérotées sur un chariot, éclairage d'atelier de nuit.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 46 — Ordonnancement (2)

`assets/generated/bg_ch2_s46.jpg`

```text
Vue en plongée d'un atelier de production : plusieurs postes reliés à un grand tableau de planification lumineux par des lignes orange, flux d'ordres de fabrication matérialisés par des traits lumineux entre les machines, sol brillant.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 47 — Difficultés liées à l'ordonnancement

`assets/generated/bg_ch2_s47.jpg`

```text
Atelier saturé et tendu : goulot d'étranglement devant une machine unique, longues files de pièces en attente sur des chariots, palettes entassées, éclairage contrasté et froid, ambiance de surcharge.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 48 — Diagramme de Gantt

`assets/generated/bg_ch2_s48.jpg`

```text
Diagramme de Gantt lumineux projeté sur le mur d'un atelier sombre : barres horizontales orange et rouges alignées sur une grille temporelle, aplats de couleur, machines en silhouette au premier plan, reflet de la projection sur le sol.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 49 — Lancement / suivi de la fabrication

`assets/generated/bg_ch2_s49.jpg`

```text
Bureau de lancement de fabrication : dossiers et fiches suiveuses étalés sur un établi, terminal industriel affichant un suivi de production, bons de travail, chariot de pièces prêt à partir, arrière-plan d'atelier flou.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 50 — Intercalaire MRP / MRP2

`assets/generated/bg_ch2_s50.jpg`

```text
Atelier sombre vu de loin avec un large espace vide à gauche ; à droite, un hologramme bleu et orange représentant un arbre de nomenclature industrielle (produit fini, sous-ensembles, composants, flèches), fines particules lumineuses.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 51 — Définitions MRP / MRP2

`assets/generated/bg_ch2_s51.jpg`

```text
Écran holographique d'un logiciel MRP dans un atelier obscur : structure de produit arborescente (produit fini → sous-ensembles → composants) en traits lumineux orange, panneaux de données flottants, capacité infinie symbolisée par des lignes ouvertes.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 52 — Limites de la gestion des stocks

`assets/generated/bg_ch2_s52.jpg`

```text
Entrepôt surchargé de nuit : palettes empilées trop haut, cartons qui débordent dans les allées, rayonnages pleins, chariot élévateur immobile, impression d'excès de stock et d'encombrement.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

---

# Chapitre 2 — 20 prochaines (53, 54, 55, 61 → 68, 71 → 79)

### Slide 53 — Besoins indépendants / dépendants

`assets/generated/bg_ch2_s53.jpg`

```text
Atelier sombre avec, à gauche, un présentoir de produits finis éclairé (demande client) et, à droite, un jeu de composants étalés en éclaté sur un établi, reliés par de fins traits lumineux — opposition entre besoins externes et internes.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 54 — Principe du MRP

`assets/generated/bg_ch2_s54.jpg`

```text
Écran holographique central montrant l'éclatement d'un produit fini en sous-ensembles puis en composants, avec remontée des besoins dans le temps (lignes orange descendant en cascade) ; atelier sombre, pièces réelles au premier plan.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 55 — Conditions préalables MRP/MRP2

`assets/generated/bg_ch2_s55.jpg`

```text
Bureau d'ingénierie sombre : nomenclatures et gammes imprimées étalées, étagères de pièces étiquetées, horloge industrielle murale, ordinateur affichant une base de données de production — impression d'ordre, de rigueur et de données fiables.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 61 — Plan de Charge (MRP2)

`assets/generated/bg_ch2_s61.jpg`

```text
Salle de planification : deux grands écrans côte à côte affichant un histogramme de charge en barres orange et la ligne de capacité, ainsi qu'un tableau de charge par centre de travail ; machines en arrière-plan, ambiance de nuit.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 62 — Lissage du plan de charge

`assets/generated/bg_ch2_s62.jpg`

```text
Ligne de production dont la charge est nivelée : convoyeur régulier avec pièces espacées uniformément, écran affichant une courbe de charge aplatie, éclairage doux et homogène, atelier bleu nuit.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 63 — Principe du MRP2

`assets/generated/bg_ch2_s63.jpg`

```text
Écran holographique d'une boucle de rétroaction au-dessus d'un atelier sombre : plan → charge → capacité → ajustement, flèches circulaires orange et bleues formant un bouclage, machines en silhouette.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 64 — Difficultés de mise en œuvre

`assets/generated/bg_ch2_s64.jpg`

```text
Atelier en désordre contrôlé : chariot de pièces mélangées, piles de documents et de listings sur un bureau, écrans affichant des données incohérentes, ambiance froide — impression de mise en œuvre difficile.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 65 — Cercles pervers

`assets/generated/bg_ch2_s65.jpg`

```text
Deux boucles vicieuses lumineuses en spirale au-dessus d'un atelier sombre, flèches circulaires rouges et orange, machines en silhouette au sol, ambiance cyclique et pesante.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 66 — Progresser ?

`assets/generated/bg_ch2_s66.jpg`

```text
Atelier en cours d'amélioration : silhouettes d'opérateurs devant un tableau de suivi, courbe ascendante sur un écran, pièces rangées sur des étagères, lumière plus claire au fond — élan d'amélioration continue.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 67 — Conclusion MRP/MRP2

`assets/generated/bg_ch2_s67.jpg`

```text
Vue large et calme d'un atelier bien organisé la nuit : allée centrale dégagée, machines alignées de part et d'autre, faible lumière bleue, sol propre et réfléchissant.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 68 — Conclusion MRP/MRP2 (2)

`assets/generated/bg_ch2_s68.jpg`

```text
Vue en hauteur d'un atelier ordonné : flux matérialisés par de fines lignes bleues entre les postes, écran de synthèse au centre, ambiance bleu nuit apaisée, reflets sur le sol.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 71 — Intercalaire Chapitre 3 (données techniques & GPAO/ERP)

`assets/generated/bg_ch3_s71.jpg`

```text
Grande salle de serveurs sombre vue en perspective : allée centrale entre des baies lumineuses bleues à droite, large espace vide à gauche pour un titre, câbles, LED clignotantes, brume froide.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 72 — Les données

`assets/generated/bg_ch3_s72.jpg`

```text
Poste de travail d'ingénierie : écrans affichant des tables de données techniques, plans mécaniques et nomenclatures, pièces usinées sur l'établi, éclairage de nuit bleu froid.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 73 — Données et GPAO

`assets/generated/bg_ch3_s73.jpg`

```text
Écran de GPAO dans un atelier : arborescence de données (articles, nomenclatures, gammes) reliée aux machines par des lignes lumineuses bleues, terminaux industriels au premier plan, ambiance sombre.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 74 — Nomenclatures

`assets/generated/bg_ch3_s74.jpg`

```text
Vue éclatée d'un produit mécanique en pièces détachées flottant au-dessus d'un établi sombre, reliées par de fins traits lumineux orange formant une structure arborescente, très faible profondeur de champ.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 75 — État des stocks

`assets/generated/bg_ch3_s75.jpg`

```text
Étagères d'entrepôt avec bacs étiquetés, terminal portable affichant un inventaire, pièces comptées sur un chariot, allée sombre éclairée par des LED froides.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 76 — Délais d'obtention

`assets/generated/bg_ch3_s76.jpg`

```text
Horloges industrielles et calendrier lumineux au-dessus d'un atelier, pièces en attente sur des palettes, lignes temporelles orange traversant l'espace, ambiance bleu nuit.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 77 — Gammes

`assets/generated/bg_ch3_s77.jpg`

```text
Documents de gamme opératoire étalés sur un établi avec une pièce usinée, poste CNC au fond, écran listant les opérations, fines lignes numérotées lumineuses au-dessus des documents.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 78 — Capacités de production

`assets/generated/bg_ch3_s78.jpg`

```text
Atelier avec plusieurs machines identiques et un écran affichant des jauges de capacité, silhouettes d'opérateurs, ambiance bleu nuit, sol brillant.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

### Slide 79 — Priorités sur les produits

`assets/generated/bg_ch3_s79.jpg`

```text
Ligne de production avec des bacs de pièces étiquetés par ordre de priorité (couleurs chaudes), tableau de séquencement lumineux au-dessus, ambiance d'atelier sombre.

Style : photographie industrielle ultra-réaliste, ambiance bleu nuit (#0b1225) très sombre, lumière froide, légère brume, faible profondeur de champ, grain fin ; format 16:9 (1920×1080). Aucun texte lisible, aucun logo, aucune marque, aucune personne identifiable. Centre et bas de l'image sombres et peu chargés (un texte blanc sera superposé).
```

---

## Checklist rapide

| # | Slide | Fichier | Fait |
|---|---|---|---|
| 41 | Plan de Charge | `bg_ch2_s41.jpg` | ✅ |
| 42 | Plan de Charge (2) | `bg_ch2_s42.jpg` | ✅ |
| 43 | Plan de Charge (3) | `bg_ch2_s43.jpg` | ✅ |
| 44 | Équilibre charge / capacité | `bg_ch2_s44.jpg` | ✅ |
| 45 | Ordonnancement | `bg_ch2_s45.jpg` | ✅ |
| 46 | Ordonnancement (2) | `bg_ch2_s46.jpg` | ✅ |
| 47 | Difficultés liées à l'ordonnancement | `bg_ch2_s47.jpg` | ✅ |
| 48 | Diagramme de Gantt | `bg_ch2_s48.jpg` | ✅ |
| 49 | Lancement / suivi de la fabrication | `bg_ch2_s49.jpg` | ✅ |
| 50 | Intercalaire MRP / MRP2 | `bg_ch2_s50.jpg` | ✅ |
| 51 | Définitions MRP / MRP2 | `bg_ch2_s51.jpg` | ✅ |
| 52 | Limites de la gestion des stocks | `bg_ch2_s52.jpg` | ✅ |
| 53 | Besoins indépendants / dépendants | `bg_ch2_s53.jpg` | ✅ |
| 54 | Principe du MRP | `bg_ch2_s54.jpg` | ✅ |
| 55 | Conditions préalables MRP/MRP2 | `bg_ch2_s55.jpg` | ✅ |
| 61 | Plan de Charge (MRP2) | `bg_ch2_s61.jpg` | ✅ |
| 62 | Lissage du plan de charge | `bg_ch2_s62.jpg` | ✅ |
| 63 | Principe du MRP2 | `bg_ch2_s63.jpg` | ✅ |
| 64 | Difficultés de mise en œuvre | `bg_ch2_s64.jpg` | ✅ |
| 65 | Cercles pervers | `bg_ch2_s65.jpg` | ✅ |
| 66 | Progresser ? | `bg_ch2_s66.jpg` | ✅ |
| 67 | Conclusion MRP/MRP2 | `bg_ch2_s67.jpg` | ✅ |
| 68 | Conclusion MRP/MRP2 (2) | `bg_ch2_s68.jpg` | ✅ |
| 71 | Intercalaire Chapitre 3 | `bg_ch3_s71.jpg` | ✅ |
| 72 | Les données | `bg_ch3_s72.jpg` | ✅ |
| 73 | Données et GPAO | `bg_ch3_s73.jpg` | ✅ |
| 74 | Nomenclatures | `bg_ch3_s74.jpg` | ✅ |
| 75 | État des stocks | `bg_ch3_s75.jpg` | ✅ |
| 76 | Délais d'obtention | `bg_ch3_s76.jpg` | ✅ |
| 77 | Gammes | `bg_ch3_s77.jpg` | ✅ |
| 78 | Capacités de production | `bg_ch3_s78.jpg` | ✅ |
| 79 | Priorités sur les produits | `bg_ch3_s79.jpg` | ✅ |

# Dossier des fonds générés (`assets/generated/`)

Images de fond générées **par l'utilisateur** avec Gemini, associées au
diaporama par `update/_tools/build_backgrounds.py` (`CUSTOM_SLIDE_BG`).

- **Prompts à coller dans Gemini** : voir [`generation.md`](generation.md)
  (un bloc par slide + nom de fichier).
- Format livré : JPEG 1376×768 (16:9), ~600–750 Ko — suffisant pour un rendu
  1600×900.
- Nommage : `bg_chN_sNN.jpg` (`NN` = numéro de slide).

## Slides 41 → 79 — faites et associées (32 images)

| Lot | Slides | Fichiers |
|---|---|---|
| 1 (12) | 41–52 | `generated/bg_ch2_s41.jpg` … `bg_ch2_s52.jpg` |
| 2 (20) | 53, 54, 55, 61–68 | `generated/bg_ch2_s53.jpg`, `_s54`, `_s55`, `_s61` … `_s68` |
| 2 (20) | 71–79 | `generated/bg_ch3_s71.jpg` … `bg_ch3_s79.jpg` |

Détail par slide : [`generation.md`](generation.md).

56–60 ont déjà un fond IA, 69–70 sont des quiz : aucun fond sur mesure prévu.

Voile appliqué : `0,46 → 0,78` selon la luminosité de l'image
(plus léger sur l'intercalaire 71 : `0,46 → 0,60`).

## Fichiers par slide (lot 1, 41–52)

| Slide | Titre | Fichier |
|---|---|---|
| 41 | Plan de Charge | `bg_ch2_s41.jpg` |
| 42 | Plan de Charge (2) | `bg_ch2_s42.jpg` |
| 43 | Plan de Charge (3) | `bg_ch2_s43.jpg` |
| 44 | Équilibre charge / capacité | `bg_ch2_s44.jpg` |
| 45 | Ordonnancement | `bg_ch2_s45.jpg` |
| 46 | Ordonnancement (2) | `bg_ch2_s46.jpg` |
| 47 | Difficultés liées à l'ordonnancement | `bg_ch2_s47.jpg` |
| 48 | Diagramme de Gantt | `bg_ch2_s48.jpg` |
| 49 | Lancement / suivi de la fabrication | `bg_ch2_s49.jpg` |
| 50 | Intercalaire MRP / MRP2 | `bg_ch2_s50.jpg` |
| 51 | Définitions MRP / MRP2 | `bg_ch2_s51.jpg` |
| 52 | Limites de la gestion des stocks | `bg_ch2_s52.jpg` |

## Prochain lot (faire suivre `generation.md`)

Les prompts sont déjà écrits pour les slides suivantes ; déposer les images ici
avec le bon nom puis demander l'association (`CUSTOM_SLIDE_BG` +
`python update\_tools\build_backgrounds.py`).

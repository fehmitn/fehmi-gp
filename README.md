# 🏭 Présentation — Gestion de Production

Diaporama animé (HTML/CSS/JS, **un seul fichier**) : **224 slides**, 7 chapitres,
16 slides de quiz interactifs (96 questions). Construit à partir de `gp.pptx`
(30 slides) et de `slidsahre-file.pptx` (180 slides reconstruites à partir de
l'OCR des images).

🌐 **Voir la présentation en ligne : https://fehmitn.github.io/fehmi-gp/**

## Contenu du dépôt

| Fichier / dossier | Rôle |
|---|---|
| `index.html` | Le diaporama complet (~400 Ko, aucune dépendance : CSS, JS et images locales) |
| `assets/` | 42 PNG (`assets_image15–24.png`, `assets_ss_*.png`) + 31 fonds `bg_*.jpg` + 32 fonds générés `generated/bg_ch2/ch3_sNN.jpg` (~42 Mo) |
| `gp.pptx` | Source PowerPoint d'origine (30 slides) |
| `slidsahre-file.pptx` | Source des 180 slides supplémentaires (non suivi par git) |
| `update/` | Notes de session, scripts de génération/contrôle (voir `update/PROGRESSION.md`) |
| `INSTRUCTIONS-UPDATE.md` | Procédure de mise à jour depuis `gp.pptx` |
| `.v7/.v8/.v9.html` | Anciennes versions publiées (archive) |
| `_check/`, `tessdata/` | Extractions temporaires et pack OCR (gitignorés) |

## 📚 Structure des 224 slides

| Slides | Contenu | Quiz |
|---|---|---|
| 1–2 | Couverture, plan du cours | — |
| 3–30 | **Chapitre 1** — Fonction production dans l'entreprise | 29–30 |
| 31–70 | **Chapitre 2** — Planification (PIC, PDP, calcul des besoins, MRP/MRP2, ordonnancement) | 69–70 |
| 71–101 | **Chapitre 3** — Données techniques & GPAO / ERP | 100–101 |
| 102–141 | **Chapitre 3** — Gestion des stocks (Wilson, rabais, stocks de sécurité, FIFO/LIFO) | 140–141 |
| 142–160 | **Chapitre 4** — Prévisions (moyenne mobile, lissage, tendance, saisonnalité) | 159–160 |
| 161–175 | **Chapitre 5** — Kanban | 174–175 |
| 176–190 | **Chapitre 6** — Juste à Temps (SMED, maintenance, fournisseurs) | 189–190 |
| 191–224 | **Chapitre 7** — Logistique & supply chain (entrepôts, DRP, transports) | 223–224 |

Les numéros de chapitre (3, 31, 71, 102, 142, 161, 176, 191) sont des
**intercalaires** : grand titre, picto animé, fond photo du chapitre.

## 🖼️ Fonds photo

Chaque slide a un fond photo sombre avec un voile dégradé bleu nuit, pour que le
texte blanc/orange reste lisible.

### Slides d'origine (1–30)

| Slides | Fond |
|---|---|
| 1, 18, 30 | Chaîne d'assemblage Opel (Gliwice) |
| 2, 21 | Entrepôt à rayonnages de palettes |
| 3, 28 | Port conteneurs d'Anvers au crépuscule |
| 4, 24 | Usine Continental au bord du canal (Hannover) |
| 5, 6, 25 | Robots Stäubli |
| 7, 26 | Atelier de machines CNC |
| 8, 23 | Terminal à conteneurs de Bremerhaven |
| 9, 29 | Dock logistique de nuit |
| 10, 20 | Ligne d'assemblage Geely |
| 11, 19 | Ligne de production GM (Gliwice) |
| 12, 13, 27 | Entrepôt sombre, palettes filmées |
| 14, 15, 22 | Chargement conteneur au chariot élévateur |
| 16, 17 | Robots de palettisation KUKA |

### Slides slideshare (31–224)

| Chapitre | Slides | Fond |
|---|---|---|
| Ch2 — Planification | 31–40, 56–60 | **fonds sur mesure générés par IA** (`bg_ch2_*.jpg`) : atelier + Gantt / nomenclature |
| Ch2 — Planification | 41–52 | **fonds générés par l'utilisateur (Gemini)** : `assets/generated/bg_ch2_s41…s52.jpg` |
| Ch2 — Planification | 53–55, 61–68 | **fonds générés par l'utilisateur** : `generated/bg_ch2_s53…s68.jpg` |
| Ch2 — Planification | 69–70 | quiz (fond du chapitre) |
| Ch3 — Données & GPAO | 71–79 | **fonds générés par l'utilisateur** : `generated/bg_ch3_s71…s79.jpg` |
| Ch3 — ERP / GPAO | 80–101 | `bg_erp_online*.jpg` (data centers) |
| Ch3 — Stocks | 103–141 | `bg_stock_online*.jpg` (entrepôts, palettes) |
| Ch4 — Prévisions | 143–160 | `bg_forecast_online*.jpg` (Bourse, NYSE) |
| Ch5 — Kanban | 162–175 | `bg_kanban_online*.jpg` (murs de post-its) |
| Ch6 — JAT / lean | 177–190 | `bg_lean_online*.jpg` (lignes de robots) |
| Ch7 — Logistique | 192–224 | photos d'origine (port, conteneurs, quais, entrepôt) |

- Les fonds `_online` alternent 2 variantes par chapitre, avec cadrage cyclé et
  voile modulé (0,86 → 0,93) pour varier sans nuire à la lecture.
- Les fonds `bg_ch2_*` sont plus lumineux : voile allégé (0,42 → 0,76).
- Le bloc CSS `/* ===== FONDS PHOTO PAR CHAPITRE ===== */` est **généré** par
  `update/_tools/build_backgrounds.py` (idempotent) : ne pas l'éditer à la main,
  modifier plutôt le script.

⚠️ **Licences** : les photos Wikimedia sont CC0 / CC BY / CC BY-SA — les licences
CC BY et CC BY-SA **obligent à créditer les auteurs**. Ne pas supprimer
`assets/IMAGES_CREDITS.md` ni `assets/BACKGROUNDS-CREDITS.md`. Les 6 fonds
`bg_ch2_*.jpg` sont générés par IA (aucune attribution requise).

## 🎮 Utilisation

| Action | Commande |
|---|---|
| Slide suivante / précédente | `→` `Espace` `PgDn` / `←` `PgUp`, clic, swipe |
| Taille du texte | `Ctrl` `+` / `Ctrl` `−` (zoom navigateur), `+` / `−`, ou boutons `A−` / `A+` (pas de 12 %) |
| Revenir au texte par défaut | double-clic sur le pourcentage (`100 %`) |
| Plein écran | `F` ou bouton `⛶` |
| Aller à une slide | `G` puis le numéro et `Entrée` (ou champ en bas à gauche) |
| Table des matières | `T` ou bouton `☰` — 8 entrées, clic = saut au chapitre (`Échap` ferme) |
| Quiz | cliquer une carte, choisir une réponse ✅/❌, la définition s'affiche ; `↩︎ retour` |

Le compteur et les points de progression sont générés automatiquement à partir
des `<section class="slide">` : ajouter une slide met tout à jour.

Au-delà de **130 %**, les blocs côte à côte (deux cartes, deux colonnes de
définitions, cartes de quiz) s'empilent pour donner plus de largeur au texte ;
la slide devient défilable si le contenu dépasse la hauteur de l'écran
(molette, ou flèches / `PgDn` pour faire défiler avant de passer à la suivante).
Une carte de quiz retournée s'étire pour afficher toutes ses réponses, jamais
coupées.

Le grossissement suit le zoom du navigateur (`Ctrl` `+` / `Ctrl` `−`) et se
mémorise d'une session à l'autre.

## 🎯 Quiz interactifs

**16 slides, 96 questions** (6 par slide) : cartes à retourner, 4 réponses,
verdict ✅/❌ puis définition. Une slide de quiz clôt chaque chapitre
(29–30, 69–70, 100–101, 140–141, 159–160, 174–175, 189–190, 223–224), la
classe `.quiz-compact` réduisant les polices au verso pour les définitions
longues.

## 🔄 Workflow : travail sur un autre PC (dossier UPDATE)

1. Copier le dossier complet dans un dossier **`UPDATE`** sur le PC principal
   (ex. `C:\sst\UPDATE\fehmi-gp`) — le dépôt principal reste intact.
2. Ouvrir l'agent dans le dépôt principal et écrire :

   ```text
   J'AI FAIT DES MISES À JOUR DANS LE DOSSIER UPDATE. SYNCHRONISE LE DOSSIER PRINCIPAL AVEC LE DOSSIER UPDATE ET FAIS UN PUSH COMMIT SUR GITHUB.
   ```

3. L'agent compare les deux dossiers, copie les changements (modifiés,
   nouveaux, supprimés), vérifie (images, liens, rendu) puis publie :

   ```powershell
   git add .
   git commit -m "Synchronisation depuis le dossier UPDATE"
   git push
   ```

4. GitHub Pages se met à jour tout seul (1–2 min) →
   https://fehmitn.github.io/fehmi-gp/

## 🔄 Mise à jour depuis le PowerPoint

Modifier `gp.pptx`, puis :

```powershell
git add .
git commit -m "update depuis gp.pptx"
git push
```

Procédure détaillée : `INSTRUCTIONS-UPDATE.md`.

## 📝 Notes de suivi

- `update/PROGRESSION.md` — état complet du chantier (tranches 1–6, quiz, fonds,
  table des matières, points d'attention)
- `update/SESSION-2026-11-29.md` — fonds IA du chapitre 2
- `update/SESSION-2026-11-24.md`, `update/SESSION-2026-11-23.md` — sessions
  précédentes (quiz, fonds par chapitre, outils)

# Présentation de soutenance — Zellige-LoRA

Support de la soutenance, 12 slides au format 16:9. Les chiffres sont ceux du
rapport corrigé (`report/rpt-rapport.tex`) et proviennent de `results/grille/comparison.md`
et des `train_log.json` du dépôt.

**Deck en ligne :** https://claude.ai/artifact/C9qHwCXohTjYNSn8SkkRjg
(se présente en plein écran, s'exporte en PDF ou en PowerPoint depuis la page.)

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Zellige-LoRA-soutenance.pdf` | Le support à projeter — copie de secours hors-ligne |
| `deck.json` | Index : ordre des slides, sections, titre, polices |
| `deck.css` | Feuille de style partagée : palette, rythme vertical, cartes, tableaux |
| `logo-emsi.png` | Logo EMSI de la couverture (téléversé dans le deck, servi via `/_blob/…`) |
| `slides/*.html` | Une slide par fichier, un seul `<section>` chacun, notes de présentateur dans `<aside>` |

Dans le deck en ligne, ces fichiers vivent sous `project/` : `deck.json` →
`project/deck.json`, `slides/cover.html` → `project/slides/cover.html`. Le dossier
local en est la copie versionnée.

## Déroulé

| # | Slide | Fichier |
|---|---|---|
| 1 | Couverture | `cover.html` |
| 2 | Plan | `plan.html` |
| 3 | Problème et objectif | `probleme.html` |
| 4 | Jeu de données | `donnees.html` |
| 5 | Légendes : le point décisif | `legendes.html` |
| 6 | Méthode LoRA | `methode.html` |
| 7 | Protocole d'évaluation | `protocole.html` |
| 8 | Résultats | `resultats.html` |
| 9 | Quatre conclusions | `conclusions.html` |
| 10 | Surapprentissage, diversité et coût | `surapprentissage.html` |
| 11 | Démonstration et reproductibilité | `demo.html` |
| 12 | Éthique, limites et bilan | `bilan.html` |

## Charte

- **Couleurs** — encre pétrole `#10293A`, vert EMSI `#00643C`, ocre zellige `#C07A1E`,
  papier `#F6F8F7`. Sur fond sombre, l'ocre passe à `#D9A14A` pour garder le contraste.
- **Typographies** — Space Grotesk (titres), Inter (texte), chargées depuis Google Fonts.
- **Rythme vertical** — 36 px entre les blocs d'une slide, 48 px entre deux colonnes,
  24 px à l'intérieur d'une colonne, 14 à 18 px entre un intertitre et ce qu'il annonce.
  Les classes `.head`, `.block`, `.cols` et `.cols-stretch` de `deck.css` portent ces
  valeurs : les réutiliser plutôt que de poser un `gap` à la main.
- **Pied de page** — noms et pagination, posés par `.footer` et `.pageno` ; le numéro
  est un compteur CSS, il se met à jour tout seul si l'ordre des slides change.

## Regénérer le PDF

Le PDF est produit en assemblant les 12 slides dans une page unique au format
1920 × 1080, puis en l'imprimant avec Chrome sans interface :

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --no-pdf-header-footer --virtual-time-budget=20000 \
  --print-to-pdf=Zellige-LoRA-soutenance.pdf file:///chemin/vers/preview.html
```

La page d'assemblage reprend `deck.css` plus quelques règles du moteur Slides
(tailles de titres par défaut, filets de tableau, animations désactivées).
Le logo de la couverture est référencé par son URL `/_blob/…` dans le deck en ligne ;
pour l'impression locale, remplacer cette URL par `logo-emsi.png` avant le rendu.

Les polices viennent de Google Fonts : il faut donc être connecté au moment
du rendu, sinon le PDF tombe sur Arial.

## Modifier

Le deck en ligne fait foi : une retouche faite dans la page y est enregistrée
immédiatement. Après une séance de retouches, recopier les fichiers depuis le deck
vers ce dossier pour que le dépôt reste à jour.

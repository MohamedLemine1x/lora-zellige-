# Zellige-LoRA — plan du rapport (6 à 8 pages)

Titre proposé : « Zellige-LoRA — adapter un modèle texte-image à l'ornement marocain »

Le rapport final (`report/rapport.pdf`) suit ce plan. Chaque chiffre cité doit venir
de `results/comparison.md` ou d'un `train_log.json`, jamais d'une estimation.

## 1. Problème et objectif (0,5 p)
Spécialiser un modèle texte-image sur un domaine précis sans le réentraîner. Pourquoi
LoRA : rang faible, 0,3 % des paramètres, quelques dizaines de minutes de GPU.

## 2. Données (1 p)
Collecte, licences, filtrage, légendes, découpage entraînement/généralisation.
Planche de contact + extrait de `credits.csv`. Biais identifiés.

## 3. Méthode (1,5 p)
LoRA : rang, alpha, modules ciblés. Boucle d'entraînement (perte de débruitage,
accumulation de gradient, fp16). Rôle du token déclencheur et des légendes.

## 4. Protocole d'évaluation (1 p)
Les trois prompts de contrôle et pourquoi. Définition des mesures : score CLIP,
similarité de style, similarité au plus proche voisin, diversité. Limites de CLIP.

## 5. Résultats (2 p)
- Avant/après à graine fixée.
- Effet du rang (4, 8, 16, 32) : tableau + figure.
- Effet du nombre d'étapes (500, 1000, 2000) : où le respect du texte se dégrade.
- Effet de l'intensité LoRA à l'inférence.
- Coût : minutes GPU, s/pas, pic de VRAM par configuration.
- Surapprentissage : quasi-copies, écart train/holdout, perte de diversité.

## 6. Démo (0,5 p)
Captures de l'application, lien vers la vidéo.

## 7. Éthique et limites (0,5 p)
Résumé de `docs/ETHIQUE.md` : licences, artisans, mémorisation, transparence.

## 8. Conclusion (0,5 p)
Configuration retenue et justification chiffrée ; ce qu'on ferait avec plus de temps.

---

## Soutenance (10 minutes)
1. problème et intérêt de LoRA — 1 min
2. données et licences — 1 min
3. méthode — 2 min
4. résultats chiffrés (rang, étapes, coût, surapprentissage) — 3 min
5. démo en direct — 2 min
6. limites et éthique — 1 min

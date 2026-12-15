# Zellige-LoRA — brief pour l'équipe

Document de reprise : tout ce qu'il faut savoir pour écrire le rapport et préparer la
soutenance, sans avoir à relire le code. **Tous les chiffres cités ici sont mesurés**,
pas estimés ; leur source est indiquée entre parenthèses.

Dépôt : <https://github.com/MohamedLemine1x/Zellige-LoRA>

---

## 1. Le projet en trois phrases

Stable Diffusion sait dessiner à peu près n'importe quoi, mais **mal ce qu'il a peu vu** :
demandez-lui du zellige marocain, il produit un carrelage vaguement oriental, sans la
géométrie stricte des entrelacs réels.

Réentraîner le modèle entier (~860 M de paramètres) est hors de portée : des jours de GPU.
**LoRA** consiste à geler le modèle et à greffer de petites matrices dans ses couches
d'attention — on n'entraîne que les greffes, soit **0,19 % des paramètres**.

Le but du projet n'est pas le zellige : c'est de **démontrer et mesurer** qu'on peut
spécialiser un gros modèle avec 39 images et 38 minutes de GPU. Le zellige est le terrain
d'essai, choisi parce que le style est visuellement tranché (on voit tout de suite si ça
marche) et que les images sont disponibles sous licence libre.

---

## 2. Vocabulaire à maîtriser pour la soutenance

| Terme | À dire |
|---|---|
| **LoRA** | petite adaptation greffée dans un grand modèle, entraînée seule |
| **Rang** | taille de cette greffe. Rang 4 = minuscule, rang 32 = large |
| **Token déclencheur** | mot inventé (`zlg style`) qui active le style dans le prompt |
| **Intensité (scale)** | dosage de la LoRA **à la génération**, de 0 à 1,5, sans réentraîner |
| **Score CLIP** | mesure de correspondance entre une image et un texte |
| **Surapprentissage** | le modèle recopie ses images d'entraînement au lieu d'apprendre un style |

**Le piège des légendes**, à comprendre absolument : le modèle apprend comme « style »
**tout ce qui n'est pas écrit dans la légende**. Si les 39 images sont légendées à
l'identique, il range la couleur, le lieu et le cadrage dans le même sac. D'où la
relecture manuelle des 39 légendes.

---

## 3. La chaîne technique

```
Wikimedia Commons  →  tri manuel  →  512×512  →  légendes  →  LoRA  →  génération  →  évaluation
   (licences)        (24 écartées)   (dédoublonné)  (39 écrites)  (1000 pas)   (4 intensités)   (CLIP)
```

| Élément | Valeur |
|---|---|
| Modèle de base | `stable-diffusion-v1-5/stable-diffusion-v1-5`, 512×512 |
| Méthode | LoRA (`peft`) sur `to_q`, `to_k`, `to_v`, `to_out.0` de l'UNet |
| Rang retenu | 8 (alpha 8) |
| Paramètres entraînés | 1 594 368, soit **0,19 %** du modèle |
| Optimisation | AdamW, lr 1e-4, batch 1 × accumulation 4, fp16, gradient checkpointing |
| Matériel | Kaggle, Tesla T4 |

> Le dépôt `runwayml/stable-diffusion-v1-5` a été **retiré de Hugging Face** par son
> auteur. Si quelqu'un trouve cet identifiant dans un tutoriel, c'est périmé.

---

## 4. Les données

| | |
|---|---|
| Collectées | 63 images depuis Wikimedia Commons |
| **Retenues** | **39** (31 entraînement, 8 réservées au test de généralisation) |
| Écartées | 24, déplacées dans `data/raw_rejected/` — jamais supprimées |
| Licences | CC0, domaine public, CC BY, CC BY-SA uniquement |
| Traçabilité | `data/raw/credits.csv` : auteur, licence, URL de chaque image |

**Motifs de rejet** (à citer en soutenance, ça montre la rigueur) :

- **personnes identifiables** — scène de rue, portrait ;
- **autre tradition décorative** — carreaux persans (Iran) et ouzbeks (Boukhara), qui
  ressemblent au zellige mais n'en sont pas ;
- **autre médium** — 5 gravures du *Grammar of Ornament* d'Owen Jones : illustration
  plate, pas photographie ;
- pastiches modernes (pavillon Epcot), photo noir et blanc, image composite.

Les garder revenait à demander au modèle d'apprendre trois styles à la fois — ce que le
cahier des charges interdit explicitement.

**Limites assumées** (à écrire dans le rapport, pas à cacher) : 11 des 39 images viennent
de la seule médersa Al-Attarine de Fès ; 29 sur 39 sont des vues d'architecture où le
zellige n'occupe qu'un bandeau, contre 10 gros plans de motif.

---

## 5. Les résultats — tous les chiffres sont ici

Source : `results/grille/comparison.md`, figure `results/grille/comparison.png`.

### Configuration retenue : rang 8, 1000 pas, intensité 0,8

| | rang 4 | **rang 8** | rang 16 | rang 8 / 2000 pas |
|---|---|---|---|---|
| Paramètres | 797 184 | **1 594 368** | 3 188 736 | 1 594 368 |
| Capture du style @0,8 | 0,558 | **0,589** | 0,589 | 0,599 |
| Respect du prompt @0,8 | 0,323 | **0,328** | 0,336 | 0,327 |
| Mémorisation (max) @0,8 | 0,846 | **0,859** | 0,881 | 0,898 |
| Durée | 38,1 min | **38,1 min** | 38,2 min | 75,6 min |
| Pic de VRAM | 4,15 Go | **4,16 Go** | 4,19 Go | 4,16 Go |

Modèle de base (intensité 0) : style **0,517**, respect du prompt **0,330**.

### Les quatre conclusions à défendre

**A. Le travail sur les données pèse plus que les hyperparamètres.**
À rang et pas identiques, le tri des images et la relecture des légendes renversent le
résultat :

| | capture du style selon l'intensité |
|---|---|
| 19 images non triées, légendes identiques | 0,533 → 0,505 — **décroissante** |
| 39 images triées, 39 légendes distinctes | 0,517 → 0,616 — **croissante** |

C'est le résultat le plus fort du projet.

**B. Le rang ne coûte presque rien.** 38 minutes et ~4,16 Go, que l'adaptateur fasse
797 k ou 3,19 M de paramètres. Le coût est porté par le **nombre de pas**. Choisir un
petit rang « pour économiser du GPU » n'a aucun sens ici — c'est contre-intuitif et ça
fait un bon moment de soutenance.

**C. Le rang 8 est le point d'équilibre.** De 4 à 8 : +0,031 de style. De 8 à 16 : **rien**
(0,589 dans les deux cas), mais la mémorisation monte de 0,859 à 0,881. On paie un risque
sans acheter de qualité.

**D. Doubler les pas ne paie pas.** 2000 pas coûtent le double pour +0,010 de style. Pire,
à intensité 1,1 ce run **se dégrade** : respect du prompt à 0,306, le plus mauvais de la
grille, et capture du style qui redescend de 0,599 à 0,591. **C'est du surapprentissage
visible dans les chiffres** — exactement ce que le sujet demande d'étudier.

### Surapprentissage et diversité

- **Aucune quasi-copie** sur les 512 images générées : la similarité au plus proche voisin
  d'entraînement plafonne à 0,900, sous le seuil de 0,95. Le modèle a appris un style,
  pas des images.
- La tendance reste visible : elle monte avec le rang et les pas sans franchir le seuil.
- **Le style se paie en diversité** : 0,266 pour le modèle de base, ~0,22 dès que la LoRA
  s'applique, dans toutes les configurations.
- Les prompts **sans** token se dégradent légèrement (0,326 → 0,312) : le concept déborde
  un peu sur les prompts génériques.

### Coût total

**3,76 h de GPU** pour les 6 entraînements, sur un quota de 30 h/semaine.

---

## 6. Le rapport — 6 à 8 pages

Plan détaillé dans `report/PLAN.md`. **Règle absolue : tout chiffre cité doit venir de
`results/grille/comparison.md` ou d'un `train_log.json`.** Jamais d'estimation.

| § | Contenu | Pages | Dépend de |
|---|---|---|---|
| 1 | Problème et objectif — pourquoi LoRA | 0,5 | rien |
| 2 | Données — collecte, licences, tri, légendes | 1 | rien |
| 3 | Méthode — LoRA, rang, boucle d'entraînement | 1,5 | rien |
| 4 | Protocole d'évaluation — les 4 mesures, limites de CLIP | 1 | rien |
| 5 | **Résultats** — §5 ci-dessus, tableaux et figures | 2 | fait |
| 6 | Démo | 0,5 | à produire |
| 7 | Éthique et limites | 0,5 | `docs/ETHIQUE.md` |
| 8 | Conclusion — configuration retenue et justification | 0,5 | fait |

**Répartition suggérée à trois** : §1+3 (méthode), §2+7 (données et éthique),
§4+5 (évaluation et résultats) ; §6 et §8 écrits ensemble à la fin.

Figures à insérer, déjà produites :

- `results/grille/comparison.png` — les trois courbes, **la figure centrale** ;
- `results/grille/*/compare_p01.png` — avant/après à graine fixée, 4 intensités ;
- `results/review/legendes_1.png` — planche des images avec leurs légendes.

---

## 7. La soutenance — 10 minutes

| Temps | Partie | Message à faire passer |
|---|---|---|
| 1 min | Problème | SD fait mal le zellige ; réentraîner est hors de portée |
| 1 min | Données | 39 images libres, 24 écartées et pourquoi |
| 2 min | Méthode | LoRA = 0,19 % des paramètres ; token déclencheur ; intensité réglable |
| 3 min | **Résultats** | les 4 conclusions A/B/C/D, chiffres à l'appui |
| 2 min | **Démo** | prompt, curseur d'intensité, avant/après en direct |
| 1 min | Limites | diversité en baisse, corpus déséquilibré, biais |

**Conseils :**

- La diapositive la plus convaincante est l'**avant/après à graine fixée** : même bruit
  de départ, seule la LoRA change. On voit apparaître l'étoile à huit branches.
- Ne pas survendre : dire que la diversité baisse et que le corpus est déséquilibré.
  Un jury sanctionne beaucoup plus un résultat enjolivé qu'une limite assumée.
- Si on demande « pourquoi pas un rang plus élevé ? » → conclusion C.
- Si on demande « pourquoi pas plus de pas ? » → conclusion D.
- Si on demande « comment savez-vous qu'il ne recopie pas ? » → similarité au plus proche
  voisin, 0,900 max contre un seuil de 0,95, sur 512 images.

---

## 8. Où tout se trouve

| Dossier | Contenu |
|---|---|
| `notebooks/00_colab.ipynb` | chaîne complète sur Colab, du dépôt vide au modèle évalué |
| `notebooks/01` à `05` | données, référence, entraînement, évaluation, démo |
| `src/` | code réutilisable, chaque script a son `--help` |
| `configs/base.yaml` | **toute** la configuration ; surcharge : `--set train.rank=16` |
| `results/grille/` | les 4 runs : métriques, journaux, figures |
| `results/r8_s1000/` | run de référence |
| `data/raw/credits.csv` | licences et auteurs — **à citer dans le rapport** |
| `docs/` | fiche du modèle, éthique, licences |
| `kaggle/` | exécution headless sur GPU Kaggle |
| `models/zellige-lora-r8-s1000/` | **l'adaptateur retenu**, 6 Mo — la démo marche depuis un simple clone |

Reproduire un entraînement :

```bash
pip install -r requirements.txt
python src/prepare_dataset.py
python src/train_lora.py --set train.rank=8 train.max_steps=1000
python src/generate.py --lora runs/<nom> --baseline --scales 0.0 0.5 0.8 1.1
python src/evaluate.py --results results/<nom>
```

---

## 9. Ce qui reste à faire

| Tâche | Qui | État |
|---|---|---|
| Entraînements et évaluation | — | **terminé**, rien à recalculer |
| **Rapport 6–8 pages** | à répartir | à écrire |
| **Démo + vidéo** | 1 personne | notebook prêt, **à exécuter** : `notebooks/05_demo.ipynb` |
| Diapositives | à répartir | à faire |

**La démo demande une session GPU interactive** (Colab avec `--share`, ou Kaggle en mode
interactif) : un noyau en traitement par lots s'arrête à la fin du script et le lien
Gradio meurt avec lui. Compter 30 minutes, vidéo d'écran comprise.

---

## 10. Règles de travail

- **Pas de données ni de poids dans Git** — `.gitignore` est prévu pour.
  Deux exceptions volontaires : `credits.csv` (licences) et `captions.csv` (travail manuel).
- **Commits réguliers avec des messages précis**, et une contribution visible par membre :
  c'est noté.
- **Licences** : les images sont en CC BY / CC BY-SA / CC0 — attribution obligatoire dans
  le rapport. Stable Diffusion 1.5 est sous **CreativeML Open RAIL-M**, dont les
  restrictions d'usage se transmettent à notre adaptateur.
- Toute image montrée est **annoncée comme générée par IA**.

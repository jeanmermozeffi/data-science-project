# 📚 TP Deep Learning — Guide d'organisation

Un TP unique, de **clôture du bootcamp** : génération de texte caractère par caractère avec les trois architectures récurrentes vues au cours 08 (**RNN simple, LSTM, GRU**).

---

## 🗂️ Vue d'ensemble

| TP | Sujet | Type DL | Dataset | Lignes | Statut |
|----|-------|---------|---------|--------|--------|
| **TP1** | Génération de prénoms français | Génération de séquences (RNN/LSTM/GRU) | `prenoms_francais.csv` | 692 | 🎓 **Projet de clôture, à traiter en classe ou en autonomie** |

---

## 📁 Fichiers fournis

- **`TP1_GenerationTexte_ENONCE.md`** — énoncé étudiant (SANS solution)
- **`TP1_GenerationTexte_GUIDE.md`** — corrigé détaillé, pas à pas, avec tous les résultats réels obtenus
- **`TP1_GenerationTexte_GUIDE.ipynb`** — notebook exécuté de bout en bout, résultats reproductibles
- **`prenoms_francais.csv`** — 692 prénoms français réels (masculins et féminins), dédupliqués

---

## 🎯 Ce que ce TP fait travailler

```
Compétences : tokenisation caractère, construction de séquences d'entraînement,
              architectures RNN/LSTM/GRU en Keras, génération par échantillonnage
              avec température, surapprentissage sur petit dataset
Résultat attendu : SimpleRNN génère le plus de prénoms NOUVEAUX (~87%),
                   LSTM/GRU ont une meilleure accuracy d'entraînement mais
                   mémorisent davantage le corpus (taux de nouveauté plus bas)
Message clé : la métrique d'entraînement (accuracy, loss) ne mesure pas directement
              ce qu'on attend d'un générateur ; sur un petit corpus, plus de capacité
              peut signifier plus de mémorisation, pas plus de créativité
```

> 💡 **Lien avec le cours 08** : ce TD applique directement les notions de tokenisation,
> d'architectures récurrentes et de génération par température vues en cours. Le phénomène de
> mémorisation observé fait écho au problème du gradient (section 7 du cours) : LSTM/GRU
> laissent mieux circuler le gradient sur de longues séquences, ce qui leur permet justement
> de mieux ajuster (et donc parfois mémoriser) un petit corpus.

---

## ⚙️ Prérequis techniques

```bash
pip install pandas numpy tensorflow matplotlib
```

Le dataset `prenoms_francais.csv` doit être dans le même dossier que le notebook (ou importé sur Colab : panneau Fichiers → Importer).

---

## 💡 Notes pédagogiques

**Le piège pédagogique** à mettre en évidence est le même que pour le TP3 du module Machine
Learning (déséquilibre des classes) : une métrique globale favorable (ici, l'accuracy
d'entraînement du LSTM/GRU) peut masquer un défaut de fond — ici, la **mémorisation** plutôt que
la généralisation. Faites des apprenants le réflexe de toujours évaluer un modèle génératif
**qualitativement**, pas seulement sur une courbe de loss.

Si le temps le permet en classe, comparez les générations obtenues à différentes
**températures** (section 7 du guide) : c'est souvent le moment où les apprenants comprennent
le mieux la différence entre un modèle déterministe et un modèle génératif probabiliste.

---

*📘 Module Data Science — TP Deep Learning | Bootcamp Data Science*

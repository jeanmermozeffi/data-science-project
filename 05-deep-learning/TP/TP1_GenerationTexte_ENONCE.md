# 🔤 TP — Génération de Prénoms Français avec RNN, LSTM et GRU

> **Module Data Science — Deep Learning** | Projet de clôture du bootcamp, à réaliser en autonomie
> **Dataset** : `prenoms_francais.csv` (692 prénoms)
> **Prérequis** : cours "RNN, LSTM et GRU : modéliser les séquences" (`08-DeepLearning_RNN_LSTM_GRU.md`)

---

## 1. Contexte

Une application d'aide au choix de prénom (pour un futur parent, ou un studio qui nomme des personnages de fiction) souhaite proposer des **suggestions de prénoms inédits**, mais qui "sonnent" français — plutôt que de piocher dans une liste figée.

L'idée : entraîner un modèle qui apprend les **régularités** des prénoms français (quelles lettres suivent quelles autres, quelles terminaisons sont courantes...) directement à partir d'exemples réels, puis lui faire **générer** de nouvelles suites de lettres plausibles.

C'est un problème de **génération de séquences** au niveau caractère — exactement le type de tâche pour laquelle RNN, LSTM et GRU ont été conçus (cours 08).

---

## 2. Objectif

Construire, entraîner et comparer **trois générateurs de prénoms** caractère par caractère, un par architecture récurrente vue en cours : **SimpleRNN**, **LSTM**, **GRU**.

Vous devrez être capable de dire **lesquels génèrent le plus de prénoms réellement nouveaux et plausibles**, et d'expliquer les différences observées entre les trois architectures.

---

## 3. Description du dataset

Le fichier `prenoms_francais.csv` contient **692 prénoms français réels**, un par ligne :

| Colonne | Type | Description |
|---------|------|--------------|
| `prenom` | texte | un prénom français (masculin ou féminin) |

> 💡 Il n'y a ni cible à prédire au sens classique, ni valeurs manquantes : le "label" de chaque séquence de caractères est simplement **le caractère suivant** dans le même prénom.

---

## 4. Travail demandé

Réalisez un notebook complet structuré selon les étapes suivantes.

### Partie A — Exploration et prétraitement

1. Chargez `prenoms_francais.csv` et affichez le nombre de prénoms, ainsi que la distribution de leur longueur (histogramme).
2. Construisez le **vocabulaire** : l'ensemble des caractères distincts présents dans les prénoms, plus un symbole de **début** et un symbole de **fin** de mot.
3. Transformez chaque prénom en une ou plusieurs **séquences d'entraînement** : à partir d'une fenêtre de `SEQ_LEN` caractères, le modèle doit prédire le caractère suivant. Justifiez votre choix de `SEQ_LEN`.
4. Encodez vos séquences en **one-hot** (ou avec une couche d'embedding, si vous préférez aller plus loin).

### Partie B — Modélisation

5. Construisez **trois modèles Keras** de même architecture globale (une couche récurrente + une couche dense `softmax`), en changeant uniquement le type de cellule : `SimpleRNN`, `LSTM`, `GRU`.
6. Entraînez les trois modèles sur les **mêmes données**, avec un nombre d'epochs identique, en conservant une partie des données pour la validation.
7. Affichez les courbes de loss (et d'accuracy) des trois modèles sur un même graphique.

### Partie C — Génération et évaluation qualitative

8. Écrivez une fonction de génération qui part d'un contexte vide et **échantillonne** un nouveau prénom caractère par caractère, avec un paramètre de **température**.
9. Générez **au moins 15 prénoms** avec chacun des trois modèles.
10. Pour chaque modèle, calculez le **taux de nouveauté** : la proportion de prénoms générés qui ne figurent **pas** déjà dans `prenoms_francais.csv`.
11. **Question de réflexion** : le modèle avec la meilleure accuracy d'entraînement est-il forcément celui qui génère le plus de prénoms nouveaux et plausibles ? Pourquoi, d'après vous ?

### Partie D — Comparaison et conclusion

12. Résumez dans un tableau : nombre de paramètres, loss finale, temps d'entraînement, et taux de nouveauté de chaque modèle.
13. Testez l'effet de la **température** (essayez au moins 3 valeurs différentes) sur la qualité et la diversité des prénoms générés par votre meilleur modèle.
14. Concluez : quel modèle retiendriez-vous pour cette application, et pourquoi ?

---

## 5. Critères d'évaluation

| Critère | Points |
|---------|--------|
| Prétraitement (tokenisation, vocabulaire, séquences) correct et expliqué | /20 |
| Les 3 modèles sont construits et entraînés sur les mêmes données | /20 |
| Courbes comparatives claires (loss, accuracy) | /15 |
| Génération fonctionnelle avec température, taux de nouveauté calculé | /25 |
| Réflexion sur les différences entre architectures et conclusion | /20 |
| **Total** | **/100** |

---

## 6. Livrable attendu

Un **notebook Jupyter/Colab** (`.ipynb`) :
- Bien structuré (titres, sections, commentaires)
- Avec du code **propre et commenté**
- Contenant vos **interprétations écrites**, en particulier sur la question 11
- Se terminant par une **conclusion** indiquant le modèle retenu et pourquoi

---

## 7. Conseils

```
CONSEILS POUR RÉUSSIR
│
├── 🔤 Le symbole de FIN de mot est essentiel : sans lui, le modèle ne sait jamais s'arrêter
├── 🎲 Fixez vos graines aléatoires (numpy ET tensorflow) pour pouvoir reproduire vos résultats
├── ⚖️  Comparez les 3 modèles sur EXACTEMENT les mêmes données et la même taille de couche
├── 🌡️  Une température trop basse génère toujours les mêmes prénoms ; trop haute, du bruit
├── 🔍 Une bonne loss d'entraînement ne garantit PAS une bonne génération : vérifiez à l'œil
└── 📝 Documentez vos observations qualitatives, pas seulement vos métriques chiffrées
```

> 💡 **Rappel important** : ce TD est un problème de **génération de séquences**, pas de classification ni de régression. On n'évalue pas un modèle avec une accuracy de test au sens classique, mais avec la **qualité de ce qu'il génère** — une évaluation en bonne partie qualitative, comme souvent en NLP génératif.

---

*📘 Module Data Science — TP Deep Learning : Génération de prénoms | Bootcamp Data Science*

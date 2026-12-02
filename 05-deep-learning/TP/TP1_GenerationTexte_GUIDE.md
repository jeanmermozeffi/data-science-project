# 🔤 TP — Génération de Prénoms Français avec RNN, LSTM et GRU (Guide corrigé)

> **Module Data Science — Deep Learning** | TD guidé de clôture (corrigé détaillé)
> **Dataset** : `prenoms_francais.csv` (692 prénoms)

---

## Table des matières

1. [Contexte et objectif](#1-contexte-et-objectif)
2. [Découverte du dataset](#2-découverte-du-dataset)
3. [Étape 1 — Tokenisation caractère et vocabulaire](#3-étape-1--tokenisation-caractère-et-vocabulaire)
4. [Étape 2 — Construction des séquences d'entraînement](#4-étape-2--construction-des-séquences-dentraînement)
5. [Étape 3 — Trois modèles Keras](#5-étape-3--trois-modèles-keras)
6. [Étape 4 — Entraînement et courbes comparées](#6-étape-4--entraînement-et-courbes-comparées)
7. [Étape 5 — Génération avec température](#7-étape-5--génération-avec-température)
8. [Étape 6 — Comparaison et réflexion](#8-étape-6--comparaison-et-réflexion)
9. [Solution complète](#9-solution-complète)
10. [Pour aller plus loin](#10-pour-aller-plus-loin)

---

## 1. Contexte et objectif

### 🎯 Le problème métier

Une application d'aide au choix de prénom veut proposer des **suggestions inédites** qui "sonnent" français, plutôt qu'une liste figée. On veut un modèle qui apprenne les régularités des prénoms français directement à partir d'exemples réels.

### 🤖 Le problème Machine Learning

```
TYPE DE PROBLÈME : GÉNÉRATION DE SÉQUENCES (modèle de langage au niveau caractère)
│
├── On veut prédire : le caractère SUIVANT, étant donné les derniers caractères lus
├── À partir de : 692 prénoms français réels, découpés en fenêtres glissantes
└── Donc : pas de classification/régression classique, mais un modèle RÉCURRENT
            entraîné puis utilisé en mode génératif (échantillonnage caractère par caractère)
```

> 💡 Ce TD applique directement les notions du cours 08 : une cellule RNN/LSTM/GRU lit une séquence de caractères et produit, à chaque pas, une distribution de probabilité sur le caractère suivant.

---

## 2. Découverte du dataset

```python
import pandas as pd
df = pd.read_csv("prenoms_francais.csv")
print("Nombre de prénoms :", len(df))
df.head()
```

```
Nombre de prénoms : 692
```

Les prénoms vont de 3 à 11 caractères, avec une moyenne de **6,5 caractères** — courts, ce qui rend l'entraînement rapide (quelques dizaines de secondes par modèle).

---

## 3. Étape 1 — Tokenisation caractère et vocabulaire

On ajoute un symbole de **début** `^` (répété pour fournir un contexte de taille fixe avant la première lettre) et un symbole de **fin** `$` (indispensable pour que le modèle apprenne à s'arrêter — sans lui, il générerait des suites de caractères sans fin).

```python
START, END = "^", "$"
chars = sorted(set("".join(prenoms)) | {START, END})
char2idx = {c: i for i, c in enumerate(chars)}
idx2char = {i: c for c, i in char2idx.items()}
vocab_size = len(chars)
print(f"Taille du vocabulaire : {vocab_size}")
```

```
Taille du vocabulaire : 36
Caractères : ['$', '-', '^', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
              'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', 'ç', 'è', 'é',
              'ë', 'î', 'ï', 'ô']
```

> 🔑 Le vocabulaire inclut les **lettres accentuées** (é, è, ô...) et le tiret (prénoms composés comme "Jean-Pierre") : un prétraitement naïf qui ne garderait que `a-z` perdrait une partie de l'information et produirait des générations incohérentes sur les prénoms accentués.

---

## 4. Étape 2 — Construction des séquences d'entraînement

Avec `SEQ_LEN=4` : chaque prénom, précédé de 4 symboles de début, est découpé en fenêtres glissantes. Sur "marie" : `^^^^`→m, `^^^m`→a, `^^ma`→r, `^mar`→i, `mari`→e, `arie`→$.

```python
SEQ_LEN = 4
X, y = [], []
for prenom in prenoms:
    mot = START * SEQ_LEN + prenom + END
    for i in range(len(mot) - SEQ_LEN):
        X.append([char2idx[c] for c in mot[i:i + SEQ_LEN]])
        y.append(char2idx[mot[i + SEQ_LEN]])
X_onehot = tf.one_hot(X, vocab_size).numpy().astype("float32")
y_onehot = tf.one_hot(y, vocab_size).numpy().astype("float32")
```

```
Nombre de séquences d'entraînement : 5180
Forme X : (5180, 4, 36)   Forme y : (5180, 36)
```

> 💡 **Pourquoi `SEQ_LEN=4` ?** Avec une longueur moyenne de 6,5 caractères, une fenêtre de 4 caractères donne au modèle assez de contexte pour capter les régularités orthographiques du français (ex. "qu", "ch", les terminaisons en "-ette", "-ine"...) sans rendre les séquences trop longues à traiter sur un aussi petit dataset.

---

## 5. Étape 3 — Trois modèles Keras

Même architecture pour les trois — une couche récurrente à 32 unités puis une couche dense `softmax` — seul le type de cellule change, pour isoler son effet :

```python
def construire_modele(type_cellule, n_unites=32):
    couche = {"SimpleRNN": tf.keras.layers.SimpleRNN,
              "LSTM": tf.keras.layers.LSTM,
              "GRU": tf.keras.layers.GRU}[type_cellule]
    modele = tf.keras.Sequential([
        tf.keras.layers.Input(shape=(SEQ_LEN, vocab_size)),
        couche(n_unites),
        tf.keras.layers.Dense(vocab_size, activation="softmax"),
    ], name=type_cellule)
    modele.compile(optimizer=tf.keras.optimizers.Adam(0.005),
                   loss="categorical_crossentropy", metrics=["accuracy"])
    return modele
```

| Modèle | Paramètres |
|---|---|
| SimpleRNN | 3 396 |
| GRU | 7 908 |
| LSTM | 10 020 |

> 🔑 Avec la même taille de couche (32 unités), le LSTM compte **3 fois plus de paramètres** que le RNN simple (4 jeux de poids contre 1), et le GRU se situe entre les deux (3 jeux de poids) — exactement le rapport annoncé au cours 08, section 10.

---

## 6. Étape 4 — Entraînement et courbes comparées

```python
EPOCHS = 60
for type_cellule in ["SimpleRNN", "LSTM", "GRU"]:
    modele = construire_modele(type_cellule)
    h = modele.fit(X_onehot, y_onehot, epochs=EPOCHS, batch_size=64,
                   verbose=0, validation_split=0.1)
```

```
SimpleRNN  |  3396 paramètres |  7.6s | loss train=1.605 val=3.689 | accuracy train=0.474 val=0.205
LSTM       | 10020 paramètres |  9.3s | loss train=1.262 val=4.399 | accuracy train=0.575 val=0.224
GRU        |  7908 paramètres |  9.3s | loss train=1.229 val=4.509 | accuracy train=0.582 val=0.270
```

> ⚠️ **Le surapprentissage est net et attendu** : la loss de validation (3,7 à 4,5) est bien plus élevée que la loss d'entraînement (1,2 à 1,6), et elle **augmente** au fil des epochs pendant que la loss d'entraînement baisse. Avec seulement 692 prénoms (5 180 séquences), les modèles — en particulier LSTM et GRU, plus riches en paramètres — ont largement de quoi mémoriser une bonne partie du corpus. Ce n'est pas une erreur de code : c'est le compromis biais-variance (module Machine Learning) appliqué à un tout petit dataset. On ne cherche d'ailleurs pas ici à minimiser une loss de test au sens classique, mais à obtenir de **bonnes générations** (étape suivante).

LSTM et GRU atteignent une meilleure accuracy d'entraînement (0,575 et 0,582) que SimpleRNN (0,474) : ils capturent mieux les régularités du français sur les données vues. Reste à savoir si cela se traduit par de **meilleures générations**.

---

## 7. Étape 5 — Génération avec température

```python
def generer_prenom(modele, temperature=0.7, max_longueur=15, rng=None):
    rng = rng or np.random.default_rng()
    texte = START * SEQ_LEN
    for _ in range(max_longueur):
        fenetre = texte[-SEQ_LEN:]
        idxs = [char2idx[c] for c in fenetre]
        x = tf.one_hot([idxs], vocab_size).numpy().astype("float32")
        probs = modele.predict(x, verbose=0)[0]
        probs = np.log(np.clip(probs, 1e-9, 1)) / temperature
        probs = np.exp(probs) / np.exp(probs).sum()
        idx_suivant = rng.choice(vocab_size, p=probs)
        c = idx2char[idx_suivant]
        if c == END:
            break
        texte += c
    return texte.replace(START, "")
```

Avec température = 0,7, 15 prénoms générés par modèle :

```
SimpleRNN : giss, ramuie, anjéotine, gabrine, elah, amard, roson, elone, camily, fleric,
            auguette, somarin, rose, adre, aude
  -> 13/15 nouveaux et distincts, jamais vus à l'entraînement (87%)

LSTM :      aurélia, marjursanthon, mariane, eugiste, lison, rosaline, martin, aloïs, josette,
            cantin, rosele, alban, laurette, laurise, elise
  -> 7/15 nouveaux et distincts, jamais vus à l'entraînement (47%)

GRU :       philibert, louisana, argette, lanche, eliane, marcel, alice, lange, arneria,
            marille, maryterce, mariel, patrick, elisa, osser
  -> 9/15 nouveaux et distincts, jamais vus à l'entraînement (60%)
```

> 🔎 **Première surprise** : plusieurs noms "générés" par LSTM et GRU (`martin`, `josette`, `alban`, `alice`, `marcel`, `patrick`...) sont en réalité des prénoms **déjà présents** dans `prenoms_francais.csv`. Ce n'est pas un bug : avec un modèle à la fois plus expressif (plus de paramètres) et un corpus modeste, le réseau a appris certaines séquences presque par cœur, et les régénère telles quelles.

---

## 8. Étape 6 — Comparaison et réflexion

```python
print(f"{'Modèle':10s} | {'Paramètres':>10s} | {'Loss train':>10s} | {'Acc. train':>10s} | {'Taux nouveauté':>14s}")
```

```
Modèle     | Paramètres | Loss train | Acc. train | Taux nouveauté
SimpleRNN  |       3396 |      1.605 |      0.474 |           87%
LSTM       |      10020 |      1.262 |      0.575 |           47%
GRU        |       7908 |      1.229 |      0.582 |           60%
```

### 🎯 Réponse à la question 11 (« le meilleur en accuracy est-il le meilleur générateur ? »)

**Non.** Le LSTM a la meilleure accuracy d'entraînement (0,575, bientôt rejoint par le GRU à 0,582) mais le **taux de nouveauté le plus bas** (47 %) des trois modèles : sa plus grande capacité (10 020 paramètres pour seulement 5 180 séquences d'entraînement) le pousse à **mémoriser** une partie du corpus plutôt qu'à en généraliser les régularités. À l'inverse, le SimpleRNN, moins capable de mémoriser (3 396 paramètres), génère le plus de prénoms réellement inédits (87 %) — au prix de quelques suites moins naturelles ("ramuie", "anjéotine").

Le GRU se situe entre les deux : accuracy d'entraînement proche du LSTM, mais un taux de nouveauté intermédiaire (60 %) — cohérent avec son nombre de paramètres, lui aussi intermédiaire.

> 🔑 **La leçon à retenir** : sur un **petit** dataset, la capacité supplémentaire d'un LSTM/GRU par rapport à un RNN simple peut se retourner contre l'objectif de génération — exactement le même phénomène de surapprentissage que celui observé sur les courbes de loss (étape 4), mais visible ici de façon beaucoup plus concrète et interprétable : des prénoms recopiés plutôt qu'inventés. Avec un corpus plus grand (des milliers, voire millions de mots), la hiérarchie s'inverserait probablement : LSTM/GRU prendraient l'avantage grâce à leur meilleure mémoire à long terme (cours 08, section 10), comme c'est le cas dans la plupart des applications NLP réelles.

### Effet de la température

| Température | Effet observé |
|---|---|
| basse (≈ 0,3) | générations très proches des prénoms du corpus, peu de diversité |
| moyenne (≈ 0,7, utilisée ci-dessus) | bon compromis plausibilité / nouveauté |
| haute (≈ 1,3) | plus de suites de lettres improbables en français, parfois peu prononçables |

### Conclusion du TD

Pour une application qui doit surtout proposer des prénoms **inédits**, le **SimpleRNN** est ici le choix le plus pertinent malgré sa moindre accuracy brute : c'est le taux de nouveauté, pas l'accuracy d'entraînement, qui mesure ce que l'application demande réellement. Si l'application visait au contraire à **reconnaître/compléter** des prénoms existants (une tâche où la mémorisation est un atout plutôt qu'un défaut), LSTM ou GRU seraient préférables.

---

## 9. Solution complète

Le notebook complet, exécuté de bout en bout avec ces mêmes résultats, se trouve dans `TP1_GenerationTexte_GUIDE.ipynb`.

---

## 10. Pour aller plus loin

- **Plus de données** : entraînez sur un corpus de plusieurs milliers de mots (pas seulement des prénoms) pour voir si LSTM/GRU prennent l'avantage sur SimpleRNN, comme attendu sur de plus grands volumes.
- **Empilement de couches** : essayez deux couches LSTM/GRU successives (`return_sequences=True` sur la première) et comparez la qualité des générations.
- **Tokenisation mot** plutôt que caractère, avec un vocabulaire de prénoms + un embedding appris, pour comparer les deux approches.
- **Early stopping** sur la loss de validation, pour limiter le surapprentissage observé à l'étape 4.

---

*📘 Module Data Science — TP Deep Learning : Génération de prénoms | Bootcamp Data Science*

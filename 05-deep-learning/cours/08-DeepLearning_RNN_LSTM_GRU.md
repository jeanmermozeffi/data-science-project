# 🔁 RNN, LSTM et GRU : modéliser les séquences — Cours Bootcamp Data Science

> **Module Data Science — Deep Learning** | Prérequis : cours "Forward & Backward Propagation" (`03-...md`), rappel express des réseaux récurrents au cours "Encoder-Decoder and BERT" (`06-...md`, section 3)

---

## Table des matières

### Partie I — Pourquoi des réseaux récurrents ?
1. [Les réseaux denses et CNN face aux séquences](#1-les-réseaux-denses-et-cnn-face-aux-séquences)
2. [La séquence en NLP : texte, caractères, mots](#2-la-séquence-en-nlp--texte-caractères-mots)
3. [🧩 L'idée clé : une mémoire qui se propage dans le temps](#3--lidée-clé--une-mémoire-qui-se-propage-dans-le-temps)

### Partie II — Le RNN simple (Vanilla RNN)
4. [Architecture et équations d'une cellule RNN](#4-architecture-et-équations-dune-cellule-rnn)
5. [Dérouler un RNN dans le temps](#5-dérouler-un-rnn-dans-le-temps)
6. [Implémentation NumPy : le forward pass](#6-implémentation-numpy--le-forward-pass)
7. [🧩 Le gradient qui explose ou disparaît (BPTT)](#7--le-gradient-qui-explose-ou-disparaît-bptt)

### Partie III — LSTM et GRU
8. [La cellule LSTM : trois portes et un état protégé](#8-la-cellule-lstm--trois-portes-et-un-état-protégé)
9. [La cellule GRU : une version simplifiée](#9-la-cellule-gru--une-version-simplifiée)
10. [RNN vs LSTM vs GRU : la comparaison](#10-rnn-vs-lstm-vs-gru--la-comparaison)
11. [🧩 Pourquoi les portes atténuent (sans l'éliminer) le problème du gradient](#11--pourquoi-les-portes-atténuent-sans-léliminer-le-problème-du-gradient)

### Partie IV — Application NLP : génération de texte
12. [Du texte aux séquences : tokenisation et encodage](#12-du-texte-aux-séquences--tokenisation-et-encodage)
13. [Un générateur de texte avec Keras](#13-un-générateur-de-texte-avec-keras)
14. [Échantillonnage, température et évaluation qualitative](#14-échantillonnage-température-et-évaluation-qualitative)
15. [Vers le TD : génération de prénoms français](#15-vers-le-td--génération-de-prénoms-français)
16. [Conclusion](#16-conclusion)
17. [✅ Point de contrôle — RNN, LSTM et GRU](#17--point-de-contrôle--rnn-lstm-et-gru)

> 🧩 = notion ajoutée parce qu'elle est indispensable pour comprendre ou pratiquer.

> ⚙️ **Environnement** : la Partie II et la section 11 utilisent uniquement **NumPy**, dans la continuité des cours 03/05/06/07 — on y code le mécanisme interne d'un RNN et on y mesure réellement le phénomène du gradient qui s'évanouit ou explose. La Partie IV (génération de texte) utilise **TensorFlow/Keras**, comme le cours 04 sur les CNN : entraîner un LSTM compétitif à la main en NumPy dépasse le niveau de ce bootcamp. Tous les résultats affichés (courbes, prénoms générés) ont été obtenus en exécutant réellement le code ; ils sont reproductibles grâce aux graines aléatoires fixées.

---

# PARTIE I — POURQUOI DES RÉSEAUX RÉCURRENTS ?

## 1. Les réseaux denses et CNN face aux séquences

Les réseaux vus jusqu'ici ont un point commun : ils attendent une entrée de **taille fixe**. Un réseau dense (cours 03) a un nombre d'entrées figé dès sa création ; un CNN (cours 04) traite des images de dimensions fixées à l'avance.

Or beaucoup de données du monde réel sont des **séquences de longueur variable** : une phrase peut avoir 3 mots ou 50, un historique d'achats peut compter 2 transactions ou 200, une série temporelle peut durer un jour ou un an.

![Pourquoi un réseau dense classique ne sait pas lire des phrases de longueur variable : il faut soit tronquer, soit remplir de vide, alors qu'un RNN lit un token à la fois quelle que soit la longueur](images/08/01_sequence_longueur_variable.svg)

*Figure 1 — Un réseau dense force une taille d'entrée fixe : phrase trop courte → cases vides à remplir ; phrase trop longue → troncature, donc perte d'information. Un réseau récurrent, lui, traite les tokens un par un et s'adapte à n'importe quelle longueur.*

> ⚠️ **Ce n'est pas qu'une question de taille** : même en forçant une taille fixe (par exemple en complétant avec des zéros), un réseau dense classique ne sait pas que ses entrées sont **ordonnées dans le temps**. Il traiterait "chat le noir" exactement comme "le chat noir" si on lui donnait les mêmes mots dans un ordre différent aux mêmes positions.

---

## 2. La séquence en NLP : texte, caractères, mots

En traitement du langage (NLP), une séquence peut se découper à différents niveaux :

| Niveau | Exemple sur "chat" | Avantage | Inconvénient |
|--------|---------------------|----------|--------------|
| **Caractère** | `c`, `h`, `a`, `t` | petit vocabulaire, gère n'importe quel mot (même inconnu) | séquences plus longues à traiter |
| **Mot** | `chat` | séquences plus courtes, capture le sens d'un coup | vocabulaire énorme, ne gère pas les mots jamais vus |
| **Sous-mot** (hors scope ici) | `cha`, `t` | compromis entre les deux | plus complexe à mettre en œuvre |

> 🔑 **Pourquoi l'ordre compte** : "le chien mord le facteur" et "le facteur mord le chien" contiennent exactement les mêmes mots, mais un sens opposé. Tout modèle de séquence doit donc traiter l'**ordre** comme une information à part entière, pas seulement l'ensemble des éléments.

Ce cours utilisera la **tokenisation caractère** pour son exemple guidé et son TD (section 12), car elle donne un vocabulaire très petit et un exemple rapide à entraîner. Le cours 06 (Encoder-Decoder and BERT) a déjà travaillé au niveau **mot**, avec des *embeddings*.

---

## 3. 🧩 L'idée clé : une mémoire qui se propage dans le temps

Un réseau récurrent (RNN, *Recurrent Neural Network*) résout le problème de la longueur variable avec une idée simple : **traiter la séquence un élément à la fois**, en gardant un **état caché** qui résume ce qui a été vu jusque-là, et en **réutilisant les mêmes poids** à chaque pas de temps.

```
x1 ──► [ RNN ] ──► h1 ──► [ RNN ] ──► h2 ──► [ RNN ] ──► h3 ──► ...
         ▲                  ▲                  ▲
         └── mêmes poids ───┴── mêmes poids ────┘
```

> 💡 **Analogie** : lire un livre phrase par phrase en se souvenant du résumé de ce qu'on a lu jusque-là, plutôt que de devoir tenir tout le livre en mémoire d'un coup. Le "résumé courant" est mis à jour à chaque nouvelle phrase — c'est exactement le rôle de l'état caché h_t.

Le cours 06 (section 3) a déjà entraperçu cette idée pour introduire le seq2seq, en signalant que les variantes LSTM et GRU restaient "hors scope". C'est précisément l'objet de ce cours : comprendre **comment** elles fonctionnent, **pourquoi** elles existent, et **quand** les utiliser.

---

# PARTIE II — LE RNN SIMPLE (VANILLA RNN)

## 4. Architecture et équations d'une cellule RNN

À chaque pas de temps *t*, la cellule RNN reçoit l'entrée courante x_t et l'état caché précédent h_{t-1}, et produit un nouvel état caché :

$$h_t = \tanh(W_{xh}\, x_t + W_{hh}\, h_{t-1} + b_h)$$

Si une sortie est nécessaire à ce pas de temps :

$$y_t = W_{hy}\, h_t + b_y$$

| Symbole | Rôle | Dimension typique |
|---------|------|---------------------|
| $x_t$ | entrée au pas de temps *t* (ex. embedding d'un caractère) | $(1, n_x)$ |
| $h_t$ | état caché — la "mémoire" après avoir vu $x_1, ..., x_t$ | $(1, n_h)$ |
| $W_{xh}$ | poids entrée → caché | $(n_x, n_h)$ |
| $W_{hh}$ | poids **récurrents** caché → caché | $(n_h, n_h)$ |
| $W_{hy}$ | poids caché → sortie | $(n_h, n_y)$ |

> 🔑 **Un seul jeu de poids pour toute la séquence** : contrairement à un réseau à 50 couches qui aurait 50 jeux de poids différents, un RNN qui lit une séquence de 50 tokens réutilise **les mêmes** $W_{xh}$, $W_{hh}$, $W_{hy}$ à chaque pas de temps. C'est ce qui lui permet de s'adapter à n'importe quelle longueur de séquence : le nombre de paramètres ne dépend pas de la longueur.

---

## 5. Dérouler un RNN dans le temps

![Une seule cellule RNN, déroulée dans le temps : les mêmes poids Wxh, Whh, Why sont réutilisés à chaque pas, et l'état caché se propage de proche en proche](images/08/02_rnn_cellule_deroulee.svg)

*Figure 2 — La même cellule est appliquée à chaque pas de temps. On parle de "dérouler" (unroll) le RNN : visuellement, cela ressemble à un réseau profond de *T* couches, sauf que ces "couches" partagent toutes les mêmes poids.*

Cette vue "déroulée" est essentielle pour comprendre l'entraînement : la backpropagation s'y applique exactement comme sur un réseau profond classique (cours 03), sauf qu'elle doit désormais traverser le temps — on parle de **backpropagation through time** (BPTT, section 7).

---

## 6. Implémentation NumPy : le forward pass

Codons le forward pass d'une cellule RNN et déroulons-le sur une courte séquence jouet.

```python
import numpy as np

def tanh(x):
    return np.tanh(x)

rng = np.random.default_rng(0)

n_x, n_h, n_y = 4, 6, 3                                  # tailles d'entrée, d'état caché, de sortie

Wxh = rng.normal(0, 0.5, (n_x, n_h))
Whh = rng.normal(0, 0.5, (n_h, n_h))
Why = rng.normal(0, 0.5, (n_h, n_y))
bh = np.zeros((1, n_h))
by = np.zeros((1, n_y))

def rnn_forward(X, h0=None):
    """X : liste de T vecteurs d'entrée (1, n_x). Retourne les états cachés et les sorties."""
    h = np.zeros((1, n_h)) if h0 is None else h0
    hs, ys = [h], []
    for xt in X:
        h = tanh(xt @ Wxh + h @ Whh + bh)
        y = h @ Why + by
        hs.append(h)
        ys.append(y)
    return hs, ys

T_demo = 5
X_demo = [rng.normal(0, 1, (1, n_x)) for _ in range(T_demo)]
hs_demo, ys_demo = rnn_forward(X_demo)

for t, (h, y) in enumerate(zip(hs_demo[1:], ys_demo), start=1):
    print(f"t={t} | h_t (normé) = {np.linalg.norm(h):.4f} | y_t = {np.round(y, 3)}")
```

```
t=1 | h_t (normé) = 1.5323 | y_t = [[ 0.071 -0.63  -0.396]]
t=2 | h_t (normé) = 1.3690 | y_t = [[-0.007  0.161  0.428]]
t=3 | h_t (normé) = 1.6842 | y_t = [[-1.005 -0.631  1.183]]
t=4 | h_t (normé) = 1.3646 | y_t = [[-0.069 -0.37  -0.631]]
t=5 | h_t (normé) = 1.6652 | y_t = [[ 0.812  0.136 -1.771]]
```

> 💡 La norme de $h_t$ reste bornée (le $\tanh$ écrase toujours ses sorties dans $]-1, 1[$) : c'est précisément cette **saturation** qui va jouer un rôle central dans le problème du gradient, section suivante.

---

## 7. 🧩 Le gradient qui explose ou disparaît (BPTT)

### 7.1 BPTT : la backpropagation du cours 03, déroulée dans le temps

Entraîner un RNN revient à calculer, pour chaque poids, le gradient de la loss — exactement comme au cours 03 — sauf que le gradient doit maintenant **remonter la chaîne des états cachés**, de $h_T$ (le dernier) jusqu'à $h_1$ (le premier). À chaque étape en arrière, le gradient est multiplié par :

$$\frac{\partial h_{t}}{\partial h_{t-1}} = \text{diag}\big(\tanh'(z_t)\big)\; W_{hh}^\top$$

Sur *T* pas de temps, le gradient qui atteint le tout premier état caché a traversé **T multiplications successives** par ce facteur. C'est ce produit répété qui pose problème :

- si le facteur est systématiquement **< 1**, le produit de 20, 40, 100 facteurs s'effondre vers **zéro** → le **gradient s'évanouit** (*vanishing gradient*) : les tout premiers éléments de la séquence ne sont presque plus corrigés.
- si le facteur est systématiquement **> 1**, le produit **explose** vers l'infini → le **gradient explose** (*exploding gradient*) : les mises à jour de poids deviennent instables (valeurs `NaN`, poids qui divergent).

### 7.2 Mesurer le phénomène, en conditions réelles

Le code ci-dessous calcule réellement, par BPTT, la norme de $\partial L/\partial h_t$ à chaque pas de temps, sur une séquence de 40 pas, dans **trois configurations** :

```python
def d_tanh(a):
    return 1 - a ** 2

def rnn_bptt_gradient_norms(T, n_x=4, n_h=6, n_y=3, seed=0, whh_scale=0.5, activation="tanh"):
    """Déroule un RNN sur T pas, calcule dL/dh_t par BPTT pour chaque t (BPTT à la main)."""
    r = np.random.default_rng(seed)
    Wxh = r.normal(0, 0.5, (n_x, n_h))
    Whh = r.normal(0, whh_scale, (n_h, n_h))
    Why = r.normal(0, 0.5, (n_h, n_y))
    X = [r.normal(0, 1, (1, n_x)) for _ in range(T)]

    h = np.zeros((1, n_h))
    hs = [h]
    for xt in X:
        z = xt @ Wxh + h @ Whh
        h = tanh(z) if activation == "tanh" else z           # "linear" : pas de saturation
        hs.append(h)

    dL_dh = (hs[-1] @ Why) @ Why.T                            # gradient arrivant sur le DERNIER état
    normes = [np.linalg.norm(dL_dh)]
    for t in reversed(range(1, len(hs) - 1)):                 # on remonte le temps
        facteur = d_tanh(hs[t + 1]) if activation == "tanh" else 1.0
        dL_dh = (dL_dh * facteur) @ Whh.T
        normes.append(np.linalg.norm(dL_dh))
    return list(reversed(normes)), Whh                        # normes[0]=t=1 ... normes[-1]=t=T

T = 40
normes_modere, Whh_m = rnn_bptt_gradient_norms(T, whh_scale=0.5, activation="tanh")
normes_sature, Whh_s = rnn_bptt_gradient_norms(T, whh_scale=1.6, activation="tanh")
normes_lineaire, Whh_l = rnn_bptt_gradient_norms(T, whh_scale=0.5, activation="linear")

for nom, normes, Whh in [("tanh, Whh modéré", normes_modere, Whh_m),
                         ("tanh, Whh plus grand", normes_sature, Whh_s),
                         ("linéaire (sans tanh), Whh modéré", normes_lineaire, Whh_l)]:
    rayon = max(abs(np.linalg.eigvals(Whh)))
    print(f"{nom:35s} | rayon spectral(Whh)={rayon:.2f} | t=1 -> {normes[0]:.2e} | t={T} -> {normes[-1]:.2e}")
```

```
tanh, Whh modéré                    | rayon spectral(Whh)=1.16 | t=1 -> 3.42e-06 | t=40 -> 3.23e+00
tanh, Whh plus grand                | rayon spectral(Whh)=3.71 | t=1 -> 5.89e-08 | t=40 -> 2.77e+00
linéaire (sans tanh), Whh modéré    | rayon spectral(Whh)=1.16 | t=1 -> 1.60e+05 | t=40 -> 6.61e+02
```

![Norme du gradient dL/dh_t à travers le temps sur 40 pas : avec tanh le gradient s'évanouit (d'autant plus que les poids récurrents sont grands, car le tanh sature davantage), sans tanh et avec un rayon spectral supérieur à 1 le gradient explose](images/08/03_gradient_norme_temps.png)

*Figure 3 — Avec $\tanh$ (courbes bleue et verte), le gradient au tout premier pas de temps ($t=1$) est **des millions de fois plus petit** qu'au dernier pas ($t=40$) : c'est le gradient qui s'évanouit. Sans $\tanh$ (courbe orange), avec les mêmes poids modérés mais un rayon spectral de $W_{hh}$ supérieur à 1, c'est l'inverse : le gradient au premier pas est **100 000 fois plus grand** qu'au dernier — c'est le gradient qui explose.*

> ⚠️ **Résultat contre-intuitif, mais réel** : augmenter l'échelle de $W_{hh}$ (de 0.5 à 1.6) ne fait **pas** exploser le gradient ici — au contraire, il s'évanouit encore plus (de $3.4\times10^{-6}$ à $5.9\times10^{-8}$) ! En cause : des poids récurrents plus grands poussent les pré-activations vers des valeurs extrêmes, où $\tanh$ **sature** ($\tanh'(z) \approx 0$). Cette saturation domine largement l'effet des poids plus grands. C'est seulement en **retirant la saturation** (colonne "linéaire") que l'on observe la véritable explosion, gouvernée par le **rayon spectral** de $W_{hh}$ (la plus grande valeur propre en valeur absolue) : supérieur à 1, le produit répété de $T$ matrices croît sans limite.
>
> 🔑 **Ce que cela signifie en pratique** : avec des activations saturantes comme $\tanh$ ou $\sigma$, le problème dominant d'un RNN simple est le **gradient qui s'évanouit**, pas l'explosion. L'explosion reste possible (elle apparaît surtout avec des activations non saturantes comme ReLU en récurrence, ou dans des cas numériquement instables), et se corrige facilement par **gradient clipping** (écrêter la norme du gradient à un seuil fixe) — un remède simple qui ne résout toutefois **pas** le problème de fond de la mémoire courte. C'est pour résoudre spécifiquement l'évanouissement, qui limite la *mémoire effective* du RNN, que LSTM et GRU ont été inventés (Partie III). Référence : Pascanu, Mikolov & Bengio, *On the difficulty of training recurrent neural networks*, 2013.

---

# PARTIE III — LSTM ET GRU

## 8. La cellule LSTM : trois portes et un état protégé

Le LSTM (*Long Short-Term Memory*, Hochreiter & Schmidhuber, 1997) résout le problème de la section 7 avec une idée centrale : séparer la mémoire à long terme (l'**état de cellule** $C_t$) de la sortie visible à court terme ($h_t$), et contrôler leurs échanges avec des **portes**.

![La cellule LSTM : un état de cellule C_t qui circule sur une "autoroute" où l'information est ajoutée ou retirée par des portes, plutôt que recalculée entièrement à chaque pas](images/08/04_lstm_cell_portes.svg)

*Figure 4 — L'état de cellule $C_t$ circule sur une "autoroute" horizontale. Trois portes, chacune une couche dense suivie d'une sigmoïde $\sigma$ (sortie entre 0 et 1, interprétable comme "laisser passer à X %"), contrôlent ce qui y entre, en sort, ou en est retiré.*

| Porte | Équation | Rôle |
|-------|----------|------|
| **Oubli** (*forget*) | $f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$ | décide ce qu'on **efface** de $C_{t-1}$ |
| **Entrée** (*input*) | $i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i)$ | décide ce qu'on **ajoute** de nouveau |
| **Candidat** | $\tilde{C}_t = \tanh(W_C \cdot [h_{t-1}, x_t] + b_C)$ | la nouvelle information candidate |
| **Mise à jour de l'état** | $C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$ | combine ancien état (filtré) et nouveauté (filtrée) |
| **Sortie** (*output*) | $o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o)$ | décide ce que $h_t$ **révèle** de $C_t$ |
| **État caché** | $h_t = o_t \odot \tanh(C_t)$ | la sortie visible, dérivée de $C_t$ |

($\odot$ = produit élément par élément, $[h_{t-1}, x_t]$ = concaténation des deux vecteurs)

> 🔑 **L'idée qui change tout** : la mise à jour de $C_t$ est une **addition** ($f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$), pas une multiplication par une matrice de poids suivie d'une saturation. Lors de la backpropagation, le gradient qui traverse cette addition ne subit **pas** la même atténuation systématique qu'un RNN simple : il peut circuler sur de longues distances quasiment intact, tant que $f_t$ reste proche de 1 (section 11).

---

## 9. La cellule GRU : une version simplifiée

Le GRU (*Gated Recurrent Unit*, Cho et coauteurs, 2014) simplifie le LSTM : il **fusionne** les portes d'oubli et d'entrée en une seule, et se passe de l'état de cellule séparé $C_t$.

![La cellule GRU : deux portes seulement (réinitialisation et mise à jour), un seul état h_t, qui interpole entre l'ancien état et un candidat](images/08/05_gru_cell_portes.svg)

*Figure 5 — Avec seulement deux portes et un seul état, le GRU est plus simple et moins coûteux que le LSTM, tout en gardant le même principe : une porte qui arbitre entre "garder l'ancien" et "adopter le nouveau".*

| Porte | Équation | Rôle |
|-------|----------|------|
| **Réinitialisation** (*reset*) | $r_t = \sigma(W_r \cdot [h_{t-1}, x_t] + b_r)$ | décide combien de $h_{t-1}$ utiliser pour calculer le candidat |
| **Candidat** | $\tilde{h}_t = \tanh(W_h \cdot [r_t \odot h_{t-1}, x_t] + b_h)$ | nouvelle information candidate |
| **Mise à jour** (*update*) | $z_t = \sigma(W_z \cdot [h_{t-1}, x_t] + b_z)$ | arbitre entre ancien état et candidat |
| **État caché** | $h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$ | interpolation directe |

> 💡 **Lecture intuitive de $z_t$** : $z_t \approx 1$ → on adopte surtout le nouveau candidat $\tilde h_t$ (le passé compte peu) ; $z_t \approx 0$ → on garde surtout l'ancien état $h_{t-1}$ (mémoire longue). C'est exactement le même rôle que le couple $(f_t, i_t)$ du LSTM, mais porté par une seule porte au lieu de deux.

---

## 10. RNN vs LSTM vs GRU : la comparaison

![Tableau comparatif visuel : RNN simple (1 porte implicite, mémoire courte, le plus rapide), LSTM (3 portes, 2 états, mémoire longue, le plus coûteux), GRU (2 portes, 1 état, mémoire longue, compromis vitesse/qualité)](images/08/06_comparaison_rnn_lstm_gru.svg)

*Figure 6 — Les trois architectures sur les mêmes critères : nombre de portes, nombre d'états, coût, et mémoire effective.*

| Critère | RNN simple | LSTM | GRU |
|---------|-----------|------|-----|
| Nombre de portes | 0 (saturation implicite du tanh) | 3 (oubli, entrée, sortie) | 2 (réinitialisation, mise à jour) |
| États internes | $h_t$ seul | $h_t$ **et** $C_t$ | $h_t$ seul |
| Paramètres récurrents (ordre de grandeur) | $\approx n_h^2$ | $\approx 4\, n_h^2$ | $\approx 3\, n_h^2$ |
| Coût de calcul par pas de temps | le plus faible | le plus élevé | intermédiaire |
| Mémoire effective (longueur de séquence gérée) | courte (quelques pas) | longue | longue (souvent ≈ LSTM) |
| Cas d'usage typique | prototypage, séquences courtes, contraintes fortes | traduction, génération de texte longue, quand la qualité prime | bon compromis qualité/vitesse, datasets modestes |

> 🔑 **Pas de gagnant universel** : en pratique, LSTM et GRU donnent souvent des performances très proches sur une même tâche (Chung et coauteurs, *Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling*, 2014) ; le GRU, moins coûteux, est souvent préféré sur des jeux de données de taille modeste ou quand les ressources de calcul sont limitées — exactement ce qu'illustrera le TD (section 15).

---

## 11. 🧩 Pourquoi les portes atténuent (sans l'éliminer) le problème du gradient

Reprenons la mise à jour de l'état de cellule du LSTM :

$$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$$

Lors de la backpropagation, le gradient qui remonte de $C_t$ vers $C_{t-1}$ passe par :

$$\frac{\partial C_t}{\partial C_{t-1}} = f_t$$

Comparé au RNN simple, où ce facteur était $\text{diag}(\tanh'(z_t))\, W_{hh}^\top$ (un produit matriciel suivi d'une saturation, section 7), ici c'est **juste la porte d'oubli $f_t$**, un vecteur de valeurs entre 0 et 1. Si le réseau apprend à maintenir $f_t$ proche de **1** pour l'information qu'il juge importante, le gradient traverse ce pas de temps avec une atténuation minime — contre une atténuation quasi systématique dans le RNN simple.

> ⚠️ **"Atténue", pas "élimine"** : si $f_t$ est proche de 0 (le réseau "décide" d'oublier), le gradient s'évanouit quand même à cet endroit précis — c'est voulu, puisque l'information a été jugée non pertinente. Sur des séquences extrêmement longues (plusieurs centaines de pas), même un LSTM/GRU bien entraîné finit par perdre en précision sur les dépendances les plus lointaines. C'est l'une des raisons qui ont poussé la recherche vers l'**attention** et les **Transformers** (cours 06), qui donnent un accès **direct** à n'importe quelle position passée, sans repasser par une chaîne d'états intermédiaires.

---

# PARTIE IV — APPLICATION NLP : GÉNÉRATION DE TEXTE

## 12. Du texte aux séquences : tokenisation et encodage

![Pipeline : texte brut -> tokenisation (caractère ou mot) -> indices entiers -> vecteurs numériques (one-hot ou embedding) -> entrée du RNN/LSTM/GRU](images/08/07_pipeline_tokenisation.svg)

*Figure 7 — Avant d'entrer dans un RNN/LSTM/GRU, le texte traverse toujours ce même pipeline en trois étapes.*

Pour la génération de texte caractère par caractère, chaque caractère est encodé en **one-hot** : un vecteur de taille égale au vocabulaire, avec un seul 1 à la position du caractère concerné. C'est le choix le plus simple pour un petit vocabulaire (quelques dizaines de caractères) — pour un vocabulaire de mots (des dizaines de milliers d'entrées), on utiliserait plutôt un **embedding** appris (cours 06, section 2), bien plus compact.

---

## 13. Un générateur de texte avec Keras

Construisons un mini-générateur de prénoms, caractère par caractère, sur un petit corpus embarqué de 24 prénoms, avec les trois cellules vues dans ce cours.

```python
import numpy as np
import tensorflow as tf

corpus = ["marie", "pierre", "claire", "julien", "camille", "antoine", "louise", "thomas",
          "manon", "hugo", "alice", "lucas", "chloe", "mathieu", "emma", "nicolas",
          "sarah", "julie", "victor", "laura", "gabriel", "lea", "arthur", "jade"]

SEQ_LEN = 3
chars = sorted(set("".join(corpus) + "."))                 # "." = marqueur de fin de mot
char2idx = {c: i for i, c in enumerate(chars)}
vocab_size = len(chars)

X, y = [], []
for mot in corpus:
    mot_pad = mot + "."
    for i in range(len(mot_pad) - SEQ_LEN):
        X.append([char2idx[c] for c in mot_pad[i:i + SEQ_LEN]])
        y.append(char2idx[mot_pad[i + SEQ_LEN]])
X_onehot = tf.one_hot(X, vocab_size).numpy()
y_onehot = tf.one_hot(y, vocab_size).numpy()

def construire_modele(type_cellule):
    couche = {"SimpleRNN": tf.keras.layers.SimpleRNN,
              "LSTM": tf.keras.layers.LSTM,
              "GRU": tf.keras.layers.GRU}[type_cellule]
    modele = tf.keras.Sequential([
        tf.keras.layers.Input(shape=(SEQ_LEN, vocab_size)),
        couche(16),                                          # 16 unités dans l'état caché
        tf.keras.layers.Dense(vocab_size, activation="softmax"),
    ])
    modele.compile(optimizer=tf.keras.optimizers.Adam(0.01), loss="categorical_crossentropy")
    return modele

historiques = {}
for type_cellule in ["SimpleRNN", "LSTM", "GRU"]:
    modele = construire_modele(type_cellule)
    h = modele.fit(X_onehot, y_onehot, epochs=60, batch_size=16, verbose=0)
    historiques[type_cellule] = h.history["loss"]
    print(f"{type_cellule:10s} | loss finale : {h.history['loss'][-1]:.4f}")
```

```
SimpleRNN  | loss finale : 0.1012
LSTM       | loss finale : 0.1142
GRU        | loss finale : 0.0755
```

> 💡 Avec un corpus aussi petit (24 mots) et des mots aussi courts (5-7 lettres en moyenne), même le RNN simple apprend très bien à les reproduire : la différence entre architectures devient surtout visible sur la **génération de nouveaux mots** (section suivante) et sur des corpus plus grands (TD, section 15).

---

## 14. Échantillonnage, température et évaluation qualitative

Pour **générer** un nouveau mot plutôt que de simplement reproduire l'entraînement, on part d'un contexte de départ et on **échantillonne** le caractère suivant selon les probabilités prédites par le modèle, modulées par une **température** $T$ :

$$p_i' = \frac{\exp(\log(p_i) / T)}{\sum_j \exp(\log(p_j) / T)}$$

| Température | Effet |
|---|---|
| $T \to 0$ | quasi déterministe : on prend presque toujours le caractère le plus probable (risque de boucles/répétitions) |
| $T = 1$ | on utilise directement les probabilités prédites par le modèle |
| $T \gg 1$ | distribution aplatie, presque uniforme : plus de hasard, plus de fautes, mais aussi plus de créativité |

```python
def generer(modele, debut, longueur=8, temperature=0.6):
    texte = debut
    for _ in range(longueur):
        fenetre = texte[-SEQ_LEN:].rjust(SEQ_LEN, " ")
        idxs = [char2idx.get(c, char2idx["."]) for c in fenetre]
        x = tf.one_hot([idxs], vocab_size).numpy()
        probs = modele.predict(x, verbose=0)[0]
        probs = np.log(probs + 1e-9) / temperature
        probs = np.exp(probs) / np.exp(probs).sum()
        idx_suivant = np.random.choice(vocab_size, p=probs)
        c = idx2char[idx_suivant]
        if c == ".":
            break
        texte += c
    return texte
```

![Courbes de loss des trois cellules (SimpleRNN, LSTM, GRU) pendant l'entraînement du mini-générateur de prénoms sur le corpus embarqué de 24 mots](images/08/08_courbe_entrainement_generation.png)

*Figure 8 — Les trois architectures convergent, sur ce tout petit corpus, vers une loss très faible : la difficulté n'est pas ici de **mémoriser** 24 mots, mais de **généraliser** à de nouveaux mots plausibles, ce que l'évaluation qualitative (en générant de nouveaux textes) permet seul de juger — une loss d'entraînement ne le dit pas.*

> ⚠️ **La loss ne dit pas tout** : un modèle qui atteint une loss quasi nulle sur son corpus d'entraînement peut très bien se contenter de **mémoriser** les mots vus, sans savoir en générer de nouveaux plausibles. C'est pourquoi la section suivante — et tout le TD — évalue la génération **qualitativement**, pas seulement sur une métrique chiffrée.

---

## 15. Vers le TD : génération de prénoms français

Le TD de ce cours (dossier `05-deep-learning/TP/`, fichiers `TP1_GenerationTexte_...`) reprend exactement ce principe, mais à plus grande échelle : **692 prénoms français réels** (`prenoms_francais.csv`), trois modèles (SimpleRNN, LSTM, GRU) à 32 unités, entraînés sur 60 epochs.

Les objectifs du TD, sans en donner la solution ici :

1. Construire le pipeline complet de tokenisation caractère sur un vrai dataset (pas seulement 24 mots).
2. Entraîner les trois architectures sur **exactement** les mêmes données et la même taille de couche, pour isoler l'effet du **type de cellule**.
3. Générer de nouveaux prénoms avec température, et mesurer un **taux de nouveauté** : quelle proportion des prénoms générés n'existe pas déjà dans le corpus d'entraînement ?
4. Discuter ce qui différencie qualitativement les trois architectures — en particulier un phénomène qui n'est pas forcément celui auquel on s'attend spontanément (indice : capacité du modèle et taille du corpus).

> 🔑 **Ce que vous devriez découvrir** : le modèle le plus "puissant" (en nombre de paramètres) n'est pas toujours celui qui génère le plus de **nouveaux** prénoms plausibles. Avec un corpus de taille modeste, un LSTM ou un GRU peuvent avoir tendance à **mémoriser** certains prénoms du corpus plutôt qu'à en inventer de nouveaux. Le TD vous fera mesurer ce phénomène, pas seulement le lire.

---

## 16. Conclusion

### 🎓 Ce qu'il faut absolument retenir

1. **Les RNN traitent les séquences un élément à la fois**, en gardant un état caché $h_t$ mis à jour avec les **mêmes poids** à chaque pas — ce qui leur permet de s'adapter à n'importe quelle longueur de séquence.

2. **La backpropagation through time (BPTT)** fait remonter le gradient à travers tous les pas de temps. Avec une activation saturante comme $\tanh$, le gradient **s'évanouit** presque toujours (démontré à la section 7, chiffres à l'appui : facteur $10^6$ entre le premier et le dernier pas de temps) ; l'**explosion** existe aussi mais apparaît surtout sans saturation, gouvernée par le rayon spectral des poids récurrents.

3. **Le LSTM** sépare un état de cellule $C_t$ (mémoire longue) d'un état caché $h_t$ (sortie visible), et contrôle leurs échanges avec **trois portes** (oubli, entrée, sortie). L'addition dans la mise à jour de $C_t$, plutôt qu'une multiplication suivie de saturation, laisse le gradient circuler beaucoup mieux.

4. **Le GRU** simplifie le LSTM avec **deux portes** (réinitialisation, mise à jour) et un seul état $h_t$ : moins de paramètres, souvent des performances comparables au LSTM.

5. **Pas de gagnant universel** entre LSTM et GRU : le choix dépend de la taille des données, des contraintes de calcul, et s'évalue empiriquement — exactement comme pour toute autre famille de modèles vue dans ce bootcamp.

6. **La tokenisation caractère** donne un petit vocabulaire et gère tout mot, au prix de séquences plus longues ; la tokenisation mot (cours 06) va plus vite mais ne gère pas les mots inconnus.

7. **Une loss d'entraînement faible ne suffit pas** à juger un générateur de texte : il faut évaluer qualitativement ce qu'il génère, et notamment distinguer génération réelle de simple mémorisation du corpus.

8. **Les RNN/LSTM/GRU restent limités sur de très longues séquences**, même avec des portes : c'est ce qui a motivé l'attention et les Transformers (cours 06), qui donnent un accès direct à n'importe quelle position passée.

### 🧭 Le mémo en une image

```
┌──────────────────────────────────────────────────────────────────────────┐
│  RNN SIMPLE   ──►  1 état h_t · mémoire COURTE · le + rapide              │
│  LSTM         ──►  h_t + C_t · 3 portes · mémoire LONGUE · le + coûteux   │
│  GRU          ──►  h_t seul  · 2 portes · mémoire LONGUE · compromis      │
│                                                                            │
│  Gradient qui s'évanouit (tanh sature) ──► portes ──► addition sur C_t    │
│  ──► le gradient circule mieux, sans que le problème disparaisse          │
│                                                                            │
│  Séquences VRAIMENT longues ──► attention / Transformers (cours 06)       │
└──────────────────────────────────────────────────────────────────────────┘
```

> 🔑 **En une phrase** : *un RNN lit une séquence avec une mémoire qui s'use vite ; LSTM et GRU ajoutent des portes pour décider explicitement quoi garder, quoi oublier, quoi révéler — sans supprimer totalement l'usure, seulement en la ralentissant beaucoup.*

---

## 17. ✅ Point de contrôle — RNN, LSTM et GRU

### 🧠 Questions de compréhension

<details>
<summary><b>1. Pourquoi un réseau dense classique ne peut-il pas traiter directement une séquence de longueur variable ?</b></summary>

Parce que son nombre d'entrées est fixé à l'avance. Il faudrait soit tronquer les séquences trop longues (perte d'information), soit compléter les séquences trop courtes avec des valeurs arbitraires — et il ne tient de toute façon pas compte explicitement de l'ordre des éléments.
</details>

<details>
<summary><b>2. Qu'est-ce qui, dans l'équation d'une cellule RNN, permet de traiter des séquences de longueur quelconque avec un nombre de paramètres fixe ?</b></summary>

Les mêmes poids $W_{xh}$, $W_{hh}$, $W_{hy}$ sont réutilisés à **chaque** pas de temps. Le nombre de paramètres ne dépend donc que des dimensions choisies (taille d'entrée, taille d'état caché), pas de la longueur de la séquence traitée.
</details>

<details>
<summary><b>3. Qu'est-ce que la BPTT, et en quoi diffère-t-elle de la backpropagation du cours 03 ?</b></summary>

C'est la même backpropagation, mais appliquée au RNN "déroulé" dans le temps : le gradient doit remonter la chaîne des états cachés $h_T \to h_{T-1} \to ... \to h_1$, en traversant à chaque étape une multiplication par $\text{diag}(\tanh'(z_t))\,W_{hh}^\top$.
</details>

<details>
<summary><b>4. Dans l'expérience de la section 7, pourquoi augmenter l'échelle de Whh a-t-il aggravé le vanishing gradient au lieu de causer une explosion ?</b></summary>

Des poids récurrents plus grands poussent les pré-activations vers des valeurs extrêmes, où $\tanh$ **sature** : sa dérivée $\tanh'(z)$ devient quasi nulle. Cet effet de saturation domine l'effet des poids plus grands, et le gradient s'évanouit donc encore plus vite.
</details>

<details>
<summary><b>5. Comment a-t-on pu observer une véritable explosion du gradient dans l'expérience de la section 7 ?</b></summary>

En retirant la fonction $\tanh$ (recurrence purement linéaire) avec un rayon spectral de $W_{hh}$ supérieur à 1 : sans saturation pour atténuer les multiplications répétées, le gradient croît sans limite au fil des pas de temps remontés.
</details>

<details>
<summary><b>6. Quelles sont les trois portes du LSTM, et à quoi sert chacune ?</b></summary>

La porte d'oubli $f_t$ décide ce qu'on efface de l'état de cellule $C_{t-1}$ ; la porte d'entrée $i_t$ décide ce qu'on ajoute de nouveau (combinée au candidat $\tilde C_t$) ; la porte de sortie $o_t$ décide ce que l'état caché $h_t$ révèle de $C_t$.
</details>

<details>
<summary><b>7. Pourquoi l'addition dans la mise à jour de C_t aide-t-elle à préserver le gradient, par rapport à un RNN simple ?</b></summary>

Le gradient qui remonte de $C_t$ à $C_{t-1}$ ne traverse qu'une multiplication par $f_t$ (un vecteur de valeurs entre 0 et 1), au lieu d'un produit matriciel suivi d'une saturation. Si $f_t$ reste proche de 1, le gradient circule avec une atténuation minime.
</details>

<details>
<summary><b>8. Quelles sont les deux portes du GRU, et que fusionnent-elles par rapport au LSTM ?</b></summary>

La porte de réinitialisation $r_t$ et la porte de mise à jour $z_t$. $z_t$ fusionne les rôles des portes d'oubli ET d'entrée du LSTM en une seule porte, qui interpole directement entre l'ancien état $h_{t-1}$ et le candidat $\tilde h_t$.
</details>

<details>
<summary><b>9. Le GRU n'a-t-il pas d'état de cellule C_t séparé — est-ce un problème ?</b></summary>

Non : le GRU transporte toute l'information dans $h_t$ seul. En pratique, il atteint des performances souvent comparables au LSTM, avec moins de paramètres et un calcul plus rapide, même sans état de cellule dédié.
</details>

<details>
<summary><b>10. Le LSTM/GRU résout-il complètement le problème du gradient qui s'évanouit ?</b></summary>

Non, il l'**atténue**. Si une porte d'oubli $f_t$ est proche de 0 (le réseau décide volontairement d'oublier), le gradient s'évanouit quand même à cet endroit. Sur des séquences extrêmement longues, même un LSTM/GRU bien entraîné perd en précision sur les dépendances les plus lointaines.
</details>

<details>
<summary><b>11. Pourquoi utilise-t-on la tokenisation caractère plutôt que mot dans l'exemple de ce cours et dans le TD ?</b></summary>

Elle donne un vocabulaire très petit (quelques dizaines de symboles), gère n'importe quel mot même inconnu, et permet un exemple rapide à entraîner sur un petit corpus — au prix de séquences plus longues que la tokenisation mot.
</details>

<details>
<summary><b>12. À quoi sert la température lors de la génération de texte, et que se passe-t-il à très haute température ?</b></summary>

Elle module les probabilités prédites avant l'échantillonnage. Une température basse rend la génération quasi déterministe (répétitive) ; une température haute aplatit les probabilités vers l'uniforme, ce qui augmente le hasard et la créativité, au prix de davantage d'erreurs.
</details>

<details>
<summary><b>13. Pourquoi une loss d'entraînement très faible ne garantit-elle pas un bon générateur de texte ?</b></summary>

Parce qu'une loss faible peut simplement signifier que le modèle a **mémorisé** le corpus d'entraînement, sans être capable de généraliser à de nouveaux exemples plausibles. Seule une évaluation qualitative de ce qui est généré (comme le taux de nouveauté mesuré dans le TD) permet de distinguer mémorisation et vraie généralisation.
</details>

<details>
<summary><b>14. Pourquoi, malgré leurs portes, LSTM et GRU restent-ils limités sur de très longues séquences, et qu'est-ce qui a été inventé pour y répondre ?</b></summary>

Parce que l'information doit toujours transiter par une chaîne d'états intermédiaires, même atténuée plus doucement qu'un RNN simple. L'attention, puis les Transformers (cours 06), donnent un accès **direct** à n'importe quelle position passée, sans repasser par cette chaîne.
</details>

### 🛠️ Exercices pratiques

1. **Rayon spectral et explosion** : dans le code de la section 7, modifiez `whh_scale` de la configuration `activation="linear"` pour tester des valeurs de 0.3, 0.8, 1.0 et 1.5. Pour chacune, calculez le rayon spectral de $W_{hh}$ et observez à partir de quel seuil le gradient commence à croître entre $t=1$ et $t=T$ plutôt qu'à décroître.
2. **Saturation du tanh** : affichez l'histogramme des valeurs de $h_t$ (section 6) pour une séquence de 40 pas avec `whh_scale=0.5` puis `whh_scale=1.6`. Combien de valeurs sont proches de $\pm 1$ (saturées) dans chaque cas ? Reliez votre observation à la section 7.
3. **GRU à la main** : en vous inspirant du code NumPy de la section 6 (RNN) et des équations de la section 9, écrivez le forward pass d'une cellule GRU en NumPy pur, et vérifiez-le sur une séquence jouet de 5 pas.
4. **Capacité vs généralisation** : dans le code Keras de la section 13, faites varier le nombre d'unités de la couche récurrente (8, 16, 32, 64) pour le LSTM. Entraînez et générez 10 nouveaux prénoms à chaque taille. Que se passe-t-il sur le taux de prénoms "nouveaux" quand la capacité augmente, à corpus constant ? Reliez votre observation à la section 15.

---

*📘 Module Data Science — RNN, LSTM et GRU | Bootcamp Data Science*

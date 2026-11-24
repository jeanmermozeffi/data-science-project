# 📋 Bilan du programme — ce qui reste à voir

> **Document instructeur** — à ne pas synchroniser vers le repo apprenant (même logique que `checkpoint/`, `scripts/`, `init/`, `backups/` : voir le README). État réalisé le 24 novembre 2026, à partir du contenu réellement présent dans le repo (pas d'hypothèse sur un programme théorique).

## Méthode

Pour chaque module, je liste ce qui est **déjà écrit et pratiqué** (cours + TP/checkpoints existants), puis ce qui **manque et mériterait d'être ajouté**, avec une priorité :
- 🔴 **Essentiel** — un data scientist junior en 2026 ne devrait pas sortir du bootcamp sans ça.
- 🟠 **Recommandé** — très utile, à caser si le planning le permet.
- 🟡 **Optionnel** — bonus, selon le temps restant et l'appétit du groupe.

---

## 01 — SQL

**Couvert** : DDL, DML, DQL, DCL, TCL (`01-sql/notions/`) + projet complet PostgreSQL « banque » (schéma, exercices, solutions, Docker).

**Manque** :
- 🟠 Fonctions fenêtrées (`window functions` : `ROW_NUMBER`, `RANK`, `LAG/LEAD`) — très demandées en entretien, naturelles après le DQL.
- 🟠 Indexation et lecture d'un plan d'exécution (`EXPLAIN`) — comprendre pourquoi une requête est lente.
- 🟡 Un aperçu NoSQL (document/colonne, ex. MongoDB) pour situer SQL par rapport au reste — pas critique si le bootcamp reste SQL-first.
- 🟡 Connexion Python ↔ SQL en pratique (SQLAlchemy / `psycopg2`) si ce pont n'est pas déjà fait ailleurs — à vérifier avec le module Python/Data Science.

## 02 — Python

**Couvert** : Introduction → Bases → Structures de données → Fonctions → OOP → TP projet final.

**Manque** :
- 🔴 **Tests automatisés (`pytest`)** : la seule trace de `pytest` dans tout le repo est dans le projet de déploiement (06). Les apprenants écrivent du code sans jamais apprendre à le tester eux-mêmes — à introduire tôt, pas seulement vu « en passant » en déploiement.
- 🟠 Gestion d'erreurs/exceptions en profondeur (`try/except/finally`, créer ses propres exceptions) si non couvert dans le chapitre Bases/Fonctions.
- 🟡 Environnements virtuels et gestion de dépendances (`venv`, `requirements.txt`) au-delà de ce qui est fait implicitement — utile avant le module Déploiement.

## 03 — Data Science (manipulation & exploration)

**Couvert** : NumPy, Pandas, Pandas Profiling, exploration de données, visualisation, lecture/écriture de fichiers, web scraping.

**Manque** :
- 🔴 **Statistiques inférentielles** : aucune trace de test d'hypothèse, p-value, intervalle de confiance, loi normale dans tout le repo (vérifié par recherche) — seule la corrélation est utilisée en exploration descriptive. C'est un trou important avant le Machine Learning, où ces notions justifient beaucoup de choix (significativité d'une différence, A/B testing).
- 🟠 Séries temporelles (tendance, saisonnalité, autocorrélation) — aucune trace de `ARIMA`/« série temporelle » dans le repo ; utile si des cas d'usage métier (ventes, trafic) sont visés.
- 🟡 Un petit détour Big Data (notion de `Spark`/traitement distribué) seulement si le public va vers des volumes qui dépassent Pandas — probablement hors scope du bootcamp actuel.

## 04 — Machine Learning

**Couvert** : panorama des familles ML, régression linéaire, arbres de décision, KNN, train/test + validation croisée + `GridSearchCV`, métriques d'évaluation, nettoyage de données + feature scaling, 4 TP filés (loyers, crédit, churn, facture).

**Manque** — c'est le module avec le plus gros écart entre ce qui est **cité** (dans des tableaux de comparaison) et ce qui est **réellement pratiqué** :
- 🔴 **Random Forest / Gradient Boosting (XGBoost)** : ces noms apparaissent uniquement comme exemples dans le cours sur le scaling (« les arbres n'ont pas besoin de mise à l'échelle ») — jamais implémentés ni entraînés en TP, alors que ce sont les modèles les plus utilisés en entreprise sur données tabulaires. Priorité n°1.
- 🔴 **Apprentissage non supervisé pratiqué** : K-Means et PCA sont mentionnés (toujours comme exemples dans le cours scaling), mais aucun TP ne fait de vrai clustering ni de vraie réduction de dimension. Le panorama du cours 01 les cite dans « les grandes familles » sans les pratiquer.
- 🟠 SVM et Naive Bayes — cités une fois (SVM, dans le même tableau de scaling), jamais pratiqués.
- 🟠 Gérer un jeu de données déséquilibré (`SMOTE`, pondération de classes) — pertinent vu que le TP3 Churn a déjà ce problème (le mémo projet note un recall « Part » à 0,61) ; un TP de rééquilibrage approfondirait ce TP existant.
- 🟡 Interprétabilité des modèles (SHAP/feature importance au-delà de ce qui existe déjà) — bonus utile avant la mise en production (lien naturel avec le module 06 scoring crédit, où l'explicabilité compte).

## 05 — Deep Learning

**Couvert** : fondamentaux IA/ML/DL, réseau de neurones (checkpoint), forward/backward propagation, CNN (conception et entraînement), transfer learning (feature extraction vs fine-tuning) — **+ en cours de rédaction** : Encoder-Decoder & BERT (06), Autoencoders / VAE / Diffusion Models (07).

**Manque** :
- 🟠 **RNN/LSTM/GRU en tant que tel** : le cours 06 (Encoder-Decoder) va devoir faire un rappel express des réseaux récurrents pour introduire le seq2seq, mais aucun cours dédié n'explique en détail le fonctionnement d'une cellule LSTM/GRU (portes d'oubli, de mise à jour) ni la backpropagation through time. Ce n'est pas bloquant pour comprendre l'attention, mais ça reste un trou pédagogique si un apprenant doit un jour travailler sur des séries temporelles avec du deep learning.
- 🟠 **GAN (réseaux antagonistes génératifs)** : sera seulement évoqué « en une phrase » dans le cours 07 pour situer le paysage des modèles génératifs (Autoencoder/VAE/Diffusion) — jamais implémenté. À considérer comme un 8e cours si le temps le permet, le trio génératif (VAE/GAN/Diffusion) étant un classique des bootcamps avancés.
- 🟡 **Au-delà de BERT (encodeur)** : le cours 06 compare brièvement BERT (encodeur) à GPT (décodeur) pour situer le cours, mais n'entre pas dans le détail des LLM génératifs modernes, du prompting, du fine-tuning de LLM (LoRA — déjà évoqué en une phrase au cours 05) ou du RAG. Vu le contexte 2026, c'est probablement la lacune la plus visible pour des recruteurs : un module « Introduction aux LLM / prompting / RAG » serait un excellent point final au parcours DL, après BERT.
- 🟡 **Apprentissage par renforcement** : cité uniquement dans le panorama du cours 04-ML (« les grandes familles de ML ») — jamais développé. Clairement optionnel vu le temps déjà consacré au DL génératif.

## 06 — Déploiement

**Couvert** : Model Serving avec Streamlit, cas complet de bout en bout (scoring crédit : modèle, logique métier, interface, 16 tests).

**Manque** :
- 🔴 **Une API au sens strict (FastAPI/Flask)** : `FastAPI` n'apparaît que cité en passant (cours Python intro + cours déploiement), jamais construit. Beaucoup d'entreprises déploient un modèle derrière une API REST plutôt que (ou en plus de) Streamlit — c'est le complément naturel du cours 06 actuel.
- 🟠 **Conteneurisation d'un service de modèle** : Docker est bien maîtrisé côté infra SQL, mais pas encore appliqué pour empaqueter l'application Streamlit/API elle-même (`Dockerfile`, image, déploiement reproductible).
- 🟠 **Suivi d'expérience / registre de modèle** (type MLflow) : aucune trace dans le repo. Utile dès qu'on entraîne plusieurs variantes d'un modèle et qu'on veut comparer/versionner proprement — s'articule bien avec les 4 TP ML déjà écrits (on pourrait les relier à un tracking d'expériences).
- 🟡 Monitoring en production (dérive du modèle, ré-entraînement) et bases de CI/CD — pertinent seulement si le bootcamp vise un profil ML engineer/MLOps plutôt que data scientist pur.

---

## Priorités transverses recommandées (si un seul choix par catégorie)

| Priorité | Ajout proposé | Pourquoi maintenant |
|---|---|---|
| 🔴 | Random Forest / Gradient Boosting (TP pratique) | Modèle le plus utilisé en entreprise sur données tabulaires, actuellement seulement cité |
| 🔴 | Clustering (K-Means) + PCA (TP pratique) | Seule brique « non supervisée » encore purement théorique |
| 🔴 | Statistiques inférentielles (tests d'hypothèse, p-value) | Prérequis conceptuel manquant avant le ML, jamais vu depuis le début |
| 🟠 | API de serving (FastAPI) | Complément naturel du cours 06 déjà écrit |
| 🟠 | Rééquilibrage de classes (SMOTE) | Peut se greffer directement sur le TP3 Churn existant |
| 🟡 | Introduction aux LLM / prompting / RAG | Clôture naturelle après le cours 06 (BERT), fort attrait recruteurs |
| 🟡 | GAN | Complète le trio génératif du cours 07, mais non bloquant |

## Ce qui N'EST PAS un trou (vérifié, pour éviter de le re-couvrir inutilement)
- Hyperparameter tuning (`GridSearchCV`/`RandomizedSearchCV`) : déjà bien traité dans `04-machine-learning/cours/03-DataScience_Train_Test_Cross_Validation.md`.
- Feature scaling et nettoyage de données : traité en profondeur dans le cours 05 du module ML.
- Transfer learning (vision) : traité en profondeur dans le cours 05 du module Deep Learning.

---

*Document instructeur — généré à la demande, à partir d'une revue du contenu réel du repo (recherches par mots-clés + lecture des tables des matières). À mettre à jour si de nouveaux cours sont ajoutés.*

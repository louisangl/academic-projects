# Projets académiques

Projets réalisés durant ma formation d'ingénieur à l'ENAC (Toulouse) et à la Sapienza Università di Roma (Erasmus 2024). Chaque projet correspond à une contrainte réelle — délai court, langage imposé, problème ouvert — ce qui reflète mieux les conditions de travail qu'un exercice libre.

---

## Aircraft Fuel Consumption — Jumeau Numérique

**Statut : en cours**  
**Stack : Python, OpenSky Network API, NumPy**

Modélisation de la consommation carburant d'un aéronef à partir de données de vol réelles (ADS-B via OpenSky Network). Le cœur du projet est un modèle physique maison — basé sur les équations de la mécanique du vol (traînée, poussée, masse) — couplé à des trajectoires réelles pour estimer la consommation et l'empreinte CO₂ par vol.

L'objectif à terme : un jumeau numérique calibrable par type d'appareil, utilisable pour comparer des scénarios de trajectoire sur leur impact environnemental.

Points techniques en cours de développement :
- Pipeline d'ingestion ADS-B (position, altitude, vitesse sol) en temps réel
- Calcul des forces aérodynamiques à partir des données de vol
- Modèle de masse carburant intégré sur la trajectoire
- Estimation CO₂ et comparaison inter-trajectoires

---

## Optimisation de Trajectoires — Algorithme Génétique

**ENAC — Projet de programmation fonctionnelle**  
**Stack : [à compléter — OCaml / Haskell / autre]**

Conception d'un algorithme génétique pour l'optimisation de trajectoires 2D en espace contraint. Le problème : trouver un chemin minimisant la consommation (proxy distance + courbure) entre deux points en présence d'obstacles, en faisant évoluer une population de solutions candidates par sélection, croisement et mutation.

Ce qui était intéressant : implémenter un algorithme intrinsèquement itératif dans un paradigme fonctionnel pur — ça force une réflexion différente sur la gestion d'état et la récursion.

---

## Simulation de Trafic Aérien — Moteur Java / MCTS

**ENAC — Projet de génie logiciel (méthode Agile)**  
**Stack : Java**

Développement d'un moteur de simulation de trafic aérien en environnement contrôlé. L'algorithme de décision des agents (aéronefs) repose sur **Monte Carlo Tree Search (MCTS)** — une approche de planification par simulation aléatoire utilisée en jeux et robotique.

Le projet a suivi une méthode Agile avec sprints et revues — autant un exercice de gestion de projet que de programmation.

Points notables :
- Modélisation des conflits de trajectoire entre agents
- Implémentation MCTS avec politiques d'exploration configurables
- Interface de visualisation du trafic simulé

---

## Cinématique Inverse — Réseau de Neurones

**Sapienza Università di Roma — Cours de Robotique & Deep Learning (Erasmus 2024)**  
**Stack : Python, PyTorch**

Résolution du problème de cinématique inverse d'un bras robotique par réseau de neurones, en remplacement des méthodes analytiques classiques. L'idée : apprendre la fonction inverse (position cible → angles des articulations) à partir de données synthétiques générées par la cinématique directe.

Points techniques :
- Génération du dataset par échantillonnage de la cinématique directe
- Architecture MLP entraînée sur la correspondance (x, y, z) → (θ₁, θ₂, θ₃)
- Évaluation de la précision de repositionnement
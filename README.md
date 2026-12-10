<p align="center"><a href="https://oppdrag.tech/"><img src="https://raw.githubusercontent.com/ForOppdrag/oppdrag-brand-assets/main/svg/01-icone-transparente.svg" width="100" alt="Oppdrag.tech"></a></p>

<h1 align="center">Oppdrag.tech Applied Research Lab</h1>
<p align="center"><strong>Artificial Intelligence · Data Science · Software Engineering</strong></p>
<p align="center">Dijon, France | Recherche appliquée et ingénierie scientifique</p>

[Site officiel](https://oppdrag.tech/) · [Profil GitHub](https://github.com/ForOppdrag) · [Programme scientifique](ROADMAP.md) · [English overview](#english)

## Mission

Ce laboratoire désigne le programme de recherche appliquée interne d'Oppdrag.tech. Il vise à étudier les méthodes, les performances et les limites des systèmes intelligents à travers des hypothèses explicites, des comparaisons contrôlées et des expérimentations reproductibles.

Ce dépôt est le portail documentaire du programme. Il ne constitue pas un laboratoire académique accrédité et ne revendique à ce stade aucune publication évaluée par les pairs.

## Orientation scientifique prioritaire

**Statistical Foundations of Reliable Machine Learning** — Fondements statistiques de la fiabilité du machine learning. Le programme privilégie l'identification et l'inférence de la performance prédictive lorsque les informations nécessaires à l'évaluation sont incomplètes ou évolutives. Les travaux sur la normalisation statistique sont mis en veille ; les autres axes ci-dessous restent des intérêts de recherche, sans engagement d'exécution simultanée.

La stratégie est exploratoire. Aucun résultat original ni publication acceptée n'est revendiqué. Voir la [charte scientifique](RESEARCH_CHARTER.md) et le [programme scientifique](ROADMAP.md).

## Axes scientifiques

| Axe | Questions étudiées | Statut |
| --- | --- | --- |
| Statistiques et apprentissage automatique | Identifiabilité du risque, évaluation sous information incomplète, robustesse et surveillance | Priorité exploratoire |
| Recherche d'information et IA documentaire | Pertinence de la récupération, fidélité des réponses, citations et abstention | Programme de recherche |
| Modèles de langage locaux | Compromis qualité, latence, mémoire et consommation de ressources | Axe envisagé |
| Intelligence documentaire | Extraction structurée et validation des informations | Axe envisagé |
| Détection d'anomalies | Robustesse, calibration et compromis précision-rappel | Axe envisagé |
| Génie logiciel | Tests, observabilité, sécurité et reproductibilité des systèmes | Axe transversal |

Les axes ci-dessus constituent un programme de travail, et non une liste de contributions scientifiques démontrées.

## Méthode

1. Définir la question de recherche et l'état de l'art.
2. Formuler les hypothèses, les baselines et les métriques avant les essais.
3. Définir le protocole, les données autorisées, les partitions et les critères de décision.
4. Exécuter les expériences et conserver les résultats bruts ainsi que les échecs.
5. Analyser l'incertitude, les limites et les menaces à la validité.
6. Soumettre les résultats à une revue interne avant toute diffusion.

## Ressources

| Document | Usage |
| --- | --- |
| [ROADMAP.md](ROADMAP.md) | Programme scientifique et jalons |
| [Gouvernance scientifique](docs/research-governance.md) | Intégrité, confidentialité, publication et revue |
| [Reproductibilité](docs/reproducibility.md) | Exigences de traçabilité expérimentale |
| [Registre des travaux](research/README.md) | État des projets et critères de publication |
| [Catalogue des publications](publications/README.md) | Références et statuts éditoriaux |
| [Protocole expérimental](templates/experiment-protocol.md) | Modèle à compléter avant les expériences |
| [Rapport expérimental](templates/experiment-report.md) | Modèle d'analyse après les expériences |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Proposer une contribution |
| [SECURITY.md](SECURITY.md) | Signalement privé des vulnérabilités |

## Démonstrateurs d'ingénierie existants

- [oppdrag-public-pocs](https://github.com/ForOppdrag/oppdrag-public-pocs) — petits démonstrateurs Python sur données synthétiques.
- [sire-madagascar-poc](https://github.com/ForOppdrag/sire-madagascar-poc) — prototypes méthodologiques d'interopérabilité et de qualité des données environnementales.

Ces dépôts illustrent des méthodes d'ingénierie ; ils ne sont pas assimilés à des articles scientifiques évalués par les pairs ni à des validations en production.

## Collaboration

Nous accueillons les échanges scientifiques et les propositions de collaboration. Les contributions publiques ne doivent inclure ni secrets, ni données personnelles, ni code propriétaire, ni travaux soumis à une obligation de confidentialité.

Contact : [contact@oppdrag.tech](mailto:contact@oppdrag.tech).

## Droits et diffusion

Le portail est accessible publiquement. Aucune licence générale de réutilisation n'est accordée à ce stade. Les licences des dépôts liés restent inchangées. Les futurs artefacts scientifiques seront publiés avec des conditions de diffusion explicites après validation.

---

## English

Oppdrag.tech Applied Research Lab is the company's internal applied research programme in Dijon, France. Our primary exploratory focus is statistical foundations of reliable machine learning, especially identification and inference of predictive performance under incomplete feedback. Other research interests include robust statistical preprocessing, information retrieval, trustworthy RAG, local language models, document intelligence, anomaly detection and software engineering.

This repository contains the research roadmap, governance principles and experimental reporting templates. It is not an accredited academic laboratory or a claim of peer-reviewed publications. Research outcomes will be distinguished from hypotheses, prototypes and planned work.

**Principles:** explicit hypotheses, controlled comparisons, reproducible experiments, transparent limitations, responsible disclosure and protection of proprietary assets.

Website: [oppdrag.tech](https://oppdrag.tech/) · Contact: [contact@oppdrag.tech](mailto:contact@oppdrag.tech).

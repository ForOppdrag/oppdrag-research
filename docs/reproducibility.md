# Standard de reproductibilité

## Avant l'expérience

Utiliser le [modèle de protocole](../templates/experiment-protocol.md). Consigner les hypothèses et le critère principal, la population et les données, les baselines, la méthode de partitionnement, les graines aléatoires, les paramètres et le budget de calcul. Prévoir les contrôles de fuite de données.

## Pendant l'expérience

Enregistrer le commit Git, les versions des dépendances et des modèles, l'environnement matériel, les configurations et les commandes exécutées. Conserver les sorties brutes autorisées et identifier les essais échoués. Séparer sélection des hyperparamètres et évaluation finale lorsque applicable.

## Après l'expérience

Présenter les métriques avec leurs unités, les effectifs et les mesures d'incertitude appropriées. Documenter les valeurs manquantes, les exclusions, les écarts et les limites de généralisation. Les résultats d'un essai synthétique ne valent pas validation sur des données de production.

## Artefacts d'une étude

Structure indicative : `README.md`, `protocol.md`, `src/`, `tests/`, `experiments/`, `results/`, `report.md`, manifeste des données et fichier de dépendances verrouillées. Ajouter une licence et des métadonnées de citation après validation des droits.

Les données non redistribuables peuvent être décrites par un manifeste sans contenu sensible. Prévoir, si possible, un jeu synthétique permettant de vérifier le fonctionnement du pipeline.

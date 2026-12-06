# Factorio Belt Lab

Base de données publique des balancers conçus et documentés pour Factorio 2.0 + Space Age.

> Le site HTML est développé séparément dans ChatGPT et consomme les fichiers JSON de ce dépôt. Ce dépôt ne contient pas le site web.

## Objectif

Construire et documenter une bibliothèque de balancers de **1 à 9 entrées** et **1 à 9 sorties**, avec des variantes pour les quatre tiers de tapis : jaune, rouge, bleu et turbo.

Les montages sont conçus pour être reproductibles en jeu. Aucune conception ne doit être marquée comme validée en jeu sans test réel.

## Organisation

- `database/belt-tiers.json` : caractéristiques de référence des quatre tiers.
- `database/balancers/index.json` : index des montages disponibles.
- `database/balancers/` : données détaillées des montages, classées par nombre d'entrées et sorties.
- `schemas/balancer.schema.json` : structure commune des fiches de balancers.\n- `docs/cours-reseaux-circuits.md` : formation progressive aux réseaux de circuits Factorio (cours 1 à 6).

## Statuts

- `theoretical` : conception calculée, pas encore simulée complètement.
- `simulated` : vérifiée par simulation logicielle, pas encore testée dans Factorio.
- `in_game_tested` : testée dans le jeu, avec version et protocole indiqués.
- `rejected` : conception qui a échoué à un contrôle ou à un test.

Ne jamais confondre simulation et validation en jeu.

## Principes de conception

1. Chaque entité est placée sur une grille avec coordonnées et orientation explicites.
2. Les tapis, répartiteurs et souterrains doivent appartenir au même tier, sauf si une fiche documente explicitement une exception.
3. Chaque variante de tier est indépendante et possède ses propres contrôles.
4. Les tests couvrent les combinaisons d'entrées partielles, les sorties bloquées et les déséquilibres de voies lorsque cela est pertinent.
5. Les performances sont documentées en items/s et distinguent débit théorique et débit réellement obtenu.
6. Les blueprints communautaires éventuels sont identifiés comme sources externes ; ils ne sont pas présentés comme des créations originales.

## Références de mécanique

Les valeurs de vitesse et les mécaniques des tapis sont basées sur le [Factorio Wiki — Belt transport system](https://wiki.factorio.com/Transport_network). Les valeurs doivent être revérifiées si une mise à jour du jeu modifie les prototypes.

# Méthode de conception et de validation

## Objectif

Développer un générateur de balancers originaux pour les configurations de 1 à 9 entrées et de 1 à 9 sorties, avec une variante indépendante pour chaque tier de tapis.

Le générateur ne doit jamais confondre une solution géométriquement plausible avec un balancer fonctionnel.

## Étapes obligatoires

1. **Définir le problème** : nombre d'entrées, nombre de sorties, type de balancer (standard, lane, throughput-unlimited), tier de tapis et contraintes.
2. **Générer une topologie candidate** : répartiteurs, tapis et tapis souterrains.
3. **Vérifier la géométrie** : coordonnées sur grille, collisions, orientations, connexions, paires de souterrains et portée autorisée.
4. **Analyser le débit** : calculer le débit théorique et repérer les goulots d'étranglement.
5. **Simuler les cas de circulation** : tester les entrées isolées, toutes les combinaisons d'entrées, les sorties indisponibles et les flux déséquilibrés.
6. **Comparer les sorties** : vérifier l'égalité des débits lorsque le type de balancer l'exige, et mesurer les écarts.
7. **Publier la fiche** : enregistrer les entités, métriques, rapports et statut de validation.

## Règles de statut

- `theoretical` : géométrie et calculs préliminaires cohérents, simulation complète non réalisée.
- `simulated` : la simulation définie pour cette famille de tests a réussi.
- `in_game_tested` : le montage a été construit et testé dans Factorio ; la version du jeu et les conditions sont consignées.
- `rejected` : au moins un contrôle obligatoire a échoué.

Un résultat `simulated` ne devient jamais automatiquement `in_game_tested`.

## Familles à couvrir

Toutes les paires `N-to-M` où N et M sont compris entre 1 et 9. Chaque famille peut avoir plusieurs variantes (compacte, débit maximal, équilibrage des voies, etc.). Les variantes de tapis jaune, rouge, bleu et turbo sont suivies séparément.

## Cas de test minimum

Pour chaque montage :
- toutes les entrées alimentées simultanément ;
- chaque entrée alimentée seule ;
- chaque combinaison non vide d'entrées, si le nombre de combinaisons reste raisonnable ;
- une ou plusieurs sorties bloquées ;
- contrôle de la symétrie et de l'équité des sorties ;
- contrôle des voies gauche et droite lorsque le montage prétend équilibrer les voies ;
- contrôle du débit maximal par tier.

## Optimisation

Les candidats peuvent être comparés selon :
1. fonctionnalité et équité des flux ;
2. absence de blocage non prévu ;
3. nombre de répartiteurs ;
4. nombre de tapis souterrains ;
5. encombrement au sol ;
6. simplicité de construction.

La compacité ne doit jamais primer sur la fonctionnalité.

## Première cible

Commencer par les cas simples et utiliser `1-to-1` comme contrôle de référence. Ensuite, progresser par complexité croissante, sans publier un montage non vérifié comme solution terminée.

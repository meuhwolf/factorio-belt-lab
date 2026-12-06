# Plan directeur — Base autonome sur Nauvis

> Document de préparation : les idées validées sont distinguées des choix qui restent à décider. Ce plan évoluera au fil de nos discussions et de la partie.

## 1. Vision du projet

Construire sur Nauvis une base industrielle modulaire, fortement organisée autour des trains et capable de fonctionner de manière autonome pendant que le joueur explore et développe les autres planètes de Factorio: Space Age.

**Principe central :** on ne quitte pas Nauvis pour développer sérieusement ailleurs tant que les systèmes essentiels de Nauvis ne savent pas fonctionner sans surveillance permanente.

Objectifs :
- Une usine qui continue à produire et à s'approvisionner sans intervention constante.
- Un réseau ferroviaire qui transporte les ressources entre les secteurs.
- Des défenses capables de signaler leurs besoins et de recevoir automatiquement du ravitaillement.
- Des circuits qui surveillent les stocks, déclenchent des demandes et remontent les alertes.
- Un tableau de bord central qui donne une vue claire de l'état de la base.
- Des installations dimensionnées à l'aide du calculateur Factorio du projet.
- Une flotte de trains polyvalents, sans affectation permanente à une ressource particulière.
- Une production électrique nucléaire mise en place tôt dès que la technologie et les ressources le permettent.
- Des robots utilisés pour la construction et les réparations, mais pas pour la logistique des marchandises.

## 2. Décisions et idées retenues

### 2.1 Organisation générale
- Base modulaire : les secteurs de production sont séparés et spécialisés.
- Pas de city blocks répétitifs. L'implantation doit être organique et adaptée à chaque usine, au terrain et aux voies ferrées.
- Les secteurs doivent pouvoir être agrandis sans devoir reconstruire toute la base.
- Les secteurs peuvent continuer à fonctionner indépendamment lorsqu'un autre secteur rencontre un problème.

### 2.2 Réseau ferroviaire
L'idée de départ est une sorte d'« autoroute ferroviaire » : une ou plusieurs grandes lignes principales, avec des lignes secondaires et des embranchements vers les mines et les secteurs industriels.

Cette organisation reste une piste, pas encore un plan définitif.
À décider plus tard :
- Ligne traversante, boucle, ou combinaison des deux.
- Nombre de voies et sens de circulation.
- Organisation des jonctions, dépassements et zones d'attente.
- Standard des trains : longueur, locomotives, wagons et types de chargement.
- Noms et règles communes des gares.

Objectif : éviter que les trains se bloquent et permettre d'ajouter de nouveaux secteurs au fil de l'expansion.

### 2.3 Flotte de trains polyvalents et dépôt
**Décision de conception retenue :** tous les trains de la flotte auront le même format et ne seront pas dédiés définitivement à une ressource (pas de « train du cuivre », « train du charbon », etc.).

Fonctionnement souhaité :
1. Les trains disponibles attendent dans un dépôt.
2. Une gare ou un secteur signale un besoin de livraison.
3. Un train disponible est affecté à une mission pour aller chercher la ressource demandée.
4. Le train livre la ressource à la gare qui en a besoin.
5. À la fin de la livraison, le système vérifie s'il existe une autre mission.
6. Si une autre mission est disponible, le train enchaîne sur cette mission.
7. Si aucune mission n'est disponible, le train retourne au dépôt et attend.

Tous les trains doivent avoir une longueur identique. Le dépôt sert de zone d'attente pour les trains inoccupés et de point de référence pour la gestion de la flotte.

**Contrainte ferme :** conception en jeu de base, sans aucun mod, sur Nintendo Switch 2 avec Factorio Space Age.

**Point technique à concevoir et tester :** les horaires et interruptions de planning de Factorio 2.0 peuvent aider à créer des itinéraires adaptatifs, mais ils ne suffisent pas à eux seuls à distribuer les ressources selon les demandes de l'usine. Il faudra étudier les conditions d'arrêt, les signaux de circuits, les limites de trains et l'organisation des gares pour construire le dispatch souhaité. Ne pas considérer le système comme résolu avant de l'avoir testé en partie.

### 2.4 Approvisionnement ferroviaire à la demande
Chaque secteur surveille ses stocks et peut signaler qu'il a besoin d'une ressource.
Le réseau doit pouvoir acheminer les ressources disponibles vers les secteurs demandeurs, en utilisant les horaires, les conditions de gare et les limites de trains.

Il faudra prévoir :
- Des seuils de stock bas et haut pour éviter les demandes répétées.
- Des réserves tampons adaptées à chaque ressource.
- Une gestion des gares sans demande pour éviter les trajets inutiles.
- Un moyen de détecter une demande qui reste sans livraison.
- Une solution de secours pour les ressources critiques.
- Une façon d'éviter que plusieurs trains répondent inutilement à la même demande.

Important : les circuits et les gares organisent la disponibilité et les demandes ; ils ne choisissent pas magiquement une destination pour un train. Le comportement dépendra aussi des horaires et de la disponibilité des gares.

### 2.5 Défenses autonomes et ravitaillement en munitions
Les défenses doivent être pensées dès la conception des secteurs et des avant-postes.

Idée déjà retenue :
1. Un coffre ou un stock de munitions est surveillé par circuit.
2. Si le stock passe sous un seuil, une lampe s'allume.
3. Le système rend disponible une demande de ravitaillement ou active la gare de livraison.
4. Un train apporte les munitions.
5. Lorsque le stock est remonté au niveau prévu, l'alerte s'éteint et la demande est clôturée.

À développer :
- Seuils d'alerte et seuils de réapprovisionnement.
- Voyants distincts : normal, stock bas, stock critique.
- Détection d'une livraison qui tarde ou d'un train indisponible.
- Ravitaillement des réparations, matériaux de construction et carburant si nécessaire.
- Défenses des mines et avant-postes éloignés.
- Protection des voies, gares et zones industrielles importantes.

Ne pas supposer que toutes les défenses consomment des munitions : le système devra être adapté au type de tourelle utilisé.

### 2.6 Circuits : un cerveau par secteur
Piste d'architecture à développer :
- Chaque secteur possède un petit système local de contrôle.
- Il surveille ses stocks, sa production, ses demandes et ses alertes.
- Il prend les décisions locales simples sans dépendre en permanence du centre.
- Il transmet les informations utiles au tableau de bord central.

Le tableau de bord central rassemble les informations ; il ne doit pas devenir un point unique qui empêche toute l'usine de fonctionner si un affichage ou un circuit central tombe en panne.

### 2.7 Tableau de bord central
Créer une salle de contrôle permettant de surveiller au minimum :

| Rubrique | Informations à afficher |
|---|---|
| Production | État des secteurs et production disponible |
| Stocks | Ressources, composants et réserves |
| Approvisionnement | Demandes en attente, livraisons et pénuries |
| Trains | Circulation, gares en attente et problèmes de transport |
| Défenses | Avant-postes en alerte, munitions et réparations |
| Énergie | Production, consommation et réserve disponible |
| Alertes | Problèmes qui demandent une intervention |

Les voyants et panneaux doivent être lisibles et hiérarchiser les alertes : information, attention, critique.
Les valeurs exactes et les moyens d'affichage seront définis pendant la conception.

### 2.9 Robots : construction et réparations uniquement
**Décision retenue :** utiliser les robots pour faciliter la construction et maintenir les installations en état, mais ne pas leur confier la logistique des ressources et des marchandises.

Usages prévus :
- Robots de construction pour poser les plans et agrandir les secteurs.
- Robots de construction pour remplacer les éléments détruits ou endommagés.
- Robots de construction pour réparer les murs, tourelles, rails, machines et autres infrastructures, avec les matériaux disponibles dans les coffres logistiques adaptés.

Limite volontaire :
- Pas de robots logistiques pour transporter les minerais, plaques, composants, munitions ou autres marchandises entre les secteurs.
- Les flux de ressources entre les mines, les dépôts et les usines doivent être assurés par les trains et, à l'intérieur d'un secteur, par les tapis et les systèmes de production prévus.
- Les robots ne doivent pas devenir un réseau de distribution qui remplace les trains.

Il faudra prévoir des zones de construction/réparation avec les robots et les matériaux nécessaires, tout en séparant clairement ces besoins des stocks de production et du réseau ferroviaire.

### 2.8 Électricité : passer au nucléaire rapidement
**Orientation retenue :** le nucléaire doit devenir une priorité de développement sur Nauvis. L'objectif est de mettre en place une production électrique nucléaire dès que la technologie, l'uranium et les ressources nécessaires sont disponibles, afin de disposer d'une alimentation importante pour l'expansion industrielle.

Préparation à prévoir :
- Repérer et exploiter une source d'uranium.
- Débloquer le traitement de l'uranium et la fabrication des cellules de combustible nucléaire.
- Dimensionner le nombre de réacteurs, échangeurs de chaleur et turbines selon les besoins calculés.
- Prévoir un approvisionnement fiable en eau et en combustible.
- Surveiller la production et la consommation électrique depuis le tableau de bord.
- Conserver une marge de sécurité et une alimentation de secours pendant la transition.

Le nucléaire ne sera pas considéré comme une solution magique : il dépend de l'approvisionnement en uranium, de la fabrication des cellules de combustible, de l'eau et du bon fonctionnement des installations. On conservera les moyens de production déjà en place tant que la centrale nucléaire n'aura pas été construite, alimentée et testée de façon fiable.

## 3. Utilisation du calculateur Factorio

Le calculateur du projet **meuhwolf/factorio-factory-planner** servira à préparer les installations avant leur construction.

Pour chaque secteur, calculer autant que possible :
- Recettes et ressources nécessaires.
- Nombre de machines et leur cadence.
- Débits d'entrée et de sortie.
- Besoins en minerais et nombre de foreuses.
- Besoins en fluides et extracteurs.
- Consommation et production électrique.
- Débits à transporter par tapis et par train.
- Marges de capacité et réserves.
- Besoins électriques de la centrale nucléaire et capacité de production visée.

Ne pas mélanger le code ou les données du calculateur avec le présent document de planification : ce document appartient au dépôt factorio-belt-lab, tandis que le calculateur reste dans son propre dépôt.

## 4. Méthode de construction proposée

L'ordre ci-dessous est une feuille de route initiale. Il pourra être ajusté selon la progression réelle de la partie et les technologies débloquées.

### Étape 1 — Poser les fondations
- Définir les besoins de départ de Nauvis.
- Choisir les standards de rails, trains et gares.
- Réserver des zones d'expansion sans imposer une grille de city blocks.
- Prévoir l'énergie, les radars et les premières défenses.
- Construire uniquement ce qui est nécessaire à la première base fonctionnelle.

### Étape 2 — Sécuriser et développer l'énergie
- Maintenir une production électrique de départ fiable.
- Préparer l'accès à l'uranium et au combustible nucléaire.
- Construire la centrale nucléaire dès que les conditions technologiques et matérielles le permettent.
- Tester l'approvisionnement en eau et en combustible, puis surveiller la production électrique.
- Garder une solution de secours et ne pas supprimer trop tôt les anciennes installations.

### Étape 3 — Mettre en place les premières productions
- Organiser les productions de base.
- Dimensionner les lignes avec le calculateur.
- Séparer progressivement les secteurs qui doivent évoluer indépendamment.
- Prévoir les points de chargement, déchargement et stockage.

### Étape 4 — Construire le réseau ferroviaire
- Mettre en service l'axe principal et ses premiers embranchements.
- Ajouter les gares des mines et des usines.
- Définir le format commun des trains et construire le dépôt.
- Tester les horaires, interruptions, signaux ferroviaires, limites de trains et zones d'attente.
- Vérifier qu'une extension du réseau ne bloque pas les lignes existantes.

### Étape 5 — Automatiser les stocks et les livraisons
- Installer les circuits de surveillance des coffres et entrepôts.
- Définir les seuils bas, hauts et critiques.
- Faire remonter les demandes des secteurs.
- Construire et tester l'affectation des trains polyvalents.
- Vérifier qu'un train peut enchaîner une autre mission ou retourner au dépôt s'il n'y a plus de demande.
- Tester les livraisons automatiques et les cas où aucune ressource n'est disponible.
- Vérifier que les robots logistiques ne sont pas utilisés pour transporter les marchandises ; la logistique inter-secteurs reste ferroviaire.

### Étape 6 — Automatiser les défenses
- Sécuriser le périmètre et les avant-postes.
- Installer les stocks de munitions et leur surveillance.
- Relier les alertes aux lampes et aux demandes de trains.
- Tester une livraison complète, puis une situation où le train ne peut pas venir.
- Prévoir les réparations et le ravitaillement des avant-postes.
- Mettre en place les robots de construction et les stocks de matériaux nécessaires aux réparations automatiques.

### Étape 7 — Construire le tableau de bord
- Définir les signaux standardisés envoyés par chaque secteur.
- Créer les voyants et panneaux de chaque rubrique.
- Afficher les alertes prioritaires et les demandes non satisfaites.
- Vérifier que le tableau de bord reste compréhensible lorsque la base grandit.

### Étape 8 — Fiabiliser et tester l'autonomie
- Vérifier les réserves de ressources critiques.
- Vérifier la robustesse de l'énergie et les solutions de secours.
- Vérifier les trains, les gares, les ravitaillements et les défenses.
- Tester les pannes possibles : mine vide, manque de carburant, manque de munitions, gare sans train, stock saturé, secteur bloqué.
- Corriger les problèmes avant de partir durablement sur une autre planète.

## 5. Conditions pour considérer Nauvis comme autonome

Avant de partir explorer une autre planète pour une longue période, vérifier que :
- Les productions essentielles continuent de fonctionner.
- Les ressources sont acheminées sans intervention manuelle constante.
- Les stocks critiques déclenchent des demandes cohérentes.
- Les trains peuvent livrer les avant-postes et les défenses.
- Les trains polyvalents savent prendre une autre mission ou retourner au dépôt.
- Les robots de construction peuvent réparer et reconstruire les infrastructures sans assurer le transport des marchandises.
- Les alertes permettent d'identifier rapidement une panne.
- L'énergie dispose d'une marge suffisante et d'une solution de secours adaptée.
- La centrale nucléaire a un approvisionnement fiable en combustible et en eau.
- Les secteurs peuvent continuer à fonctionner même si un autre secteur est en difficulté.
- Le tableau de bord donne une vision fiable de l'état général.

Cette autonomie est un objectif à tester, pas une garantie automatique : les limites du jeu, les attaques, les pénuries et les blocages devront être vérifiés en partie.

## 6. Décisions encore ouvertes

Ne pas figer ces choix avant d'en avoir discuté :
- Forme définitive du réseau ferroviaire principal : boucle, ligne traversante ou réseau hybride.
- Nombre de voies, sens de circulation et standards de trains.
- Emplacement et ordre des grands secteurs.
- Liste des ressources transportées par train et règles de nommage des gares.
- Système précis de demandes et de priorités de livraison.
- Architecture exacte du dépôt et du dispatch des trains polyvalents.
- Technologies et types de tourelles utilisés pour les défenses.
- Organisation des roboports, couverture des robots de construction et emplacements des coffres de matériaux de réparation.
- Présentation finale du tableau de bord.
- Niveau de réserve souhaité pour chaque ressource critique.
- Taille de la centrale nucléaire et marge de production visée.

## 7. Règle de travail du projet

Avancer progressivement, un système à la fois :
1. Discuter et définir le fonctionnement.
2. Le dimensionner avec le calculateur lorsque c'est pertinent.
3. Le construire dans la partie.
4. Le tester dans des conditions normales et en situation de panne.
5. Noter ce qui fonctionne et ce qui doit être amélioré.
6. Mettre à jour ce document avant de passer à l'étape suivante.

**Notre priorité n'est pas d'avoir la plus grande base le plus vite possible. Notre priorité est de construire une base organisée, extensible et fiable, qui continue à tourner pendant que nous sommes sur les autres planètes.**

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

### 2.3 Approvisionnement ferroviaire à la demande
Chaque secteur surveille ses stocks et peut signaler qu'il a besoin d'une ressource.
Le réseau doit pouvoir acheminer les ressources disponibles vers les secteurs demandeurs, en utilisant les horaires, les conditions de gare et les limites de trains.

Il faudra prévoir :
- Des seuils de stock bas et haut pour éviter les demandes répétées.
- Des réserves tampons adaptées à chaque ressource.
- Une gestion des gares sans demande pour éviter les trajets inutiles.
- Un moyen de détecter une demande qui reste sans livraison.
- Une solution de secours pour les ressources critiques.

Important : les circuits et les gares organisent la disponibilité et les demandes ; ils ne choisissent pas magiquement une destination pour un train. Le comportement dépendra aussi des horaires et de la disponibilité des gares.

### 2.4 Défenses autonomes et ravitaillement en munitions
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

### 2.5 Circuits : un cerveau par secteur
Piste d'architecture à développer :
- Chaque secteur possède un petit système local de contrôle.
- Il surveille ses stocks, sa production, ses demandes et ses alertes.
- Il prend les décisions locales simples sans dépendre en permanence du centre.
- Il transmet les informations utiles au tableau de bord central.

Le tableau de bord central rassemble les informations ; il ne doit pas devenir un point unique qui empêche toute l'usine de fonctionner si un affichage ou un circuit central tombe en panne.

### 2.6 Tableau de bord central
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

Ne pas mélanger le code ou les données du calculateur avec le présent document de planification : ce document appartient au dépôt factorio-belt-lab, tandis que le calculateur reste dans son propre dépôt.

## 4. Méthode de construction proposée

L'ordre ci-dessous est une feuille de route initiale. Il pourra être ajusté selon la progression réelle de la partie et les technologies débloquées.

### Étape 1 — Poser les fondations
- Définir les besoins de départ de Nauvis.
- Choisir les standards de rails, trains et gares.
- Réserver des zones d'expansion sans imposer une grille de city blocks.
- Prévoir l'énergie, les radars et les premières défenses.
- Construire uniquement ce qui est nécessaire à la première base fonctionnelle.

### Étape 2 — Mettre en place les premières productions
- Organiser les productions de base.
- Dimensionner les lignes avec le calculateur.
- Séparer progressivement les secteurs qui doivent évoluer indépendamment.
- Prévoir les points de chargement, déchargement et stockage.

### Étape 3 — Construire le réseau ferroviaire
- Mettre en service l'axe principal et ses premiers embranchements.
- Ajouter les gares des mines et des usines.
- Tester les horaires, signaux ferroviaires, limites de trains et zones d'attente.
- Vérifier qu'une extension du réseau ne bloque pas les lignes existantes.

### Étape 4 — Automatiser les stocks et les livraisons
- Installer les circuits de surveillance des coffres et entrepôts.
- Définir les seuils bas, hauts et critiques.
- Faire remonter les demandes des secteurs.
- Tester les livraisons automatiques et les cas où aucune ressource n'est disponible.

### Étape 5 — Automatiser les défenses
- Sécuriser le périmètre et les avant-postes.
- Installer les stocks de munitions et leur surveillance.
- Relier les alertes aux lampes et aux demandes de trains.
- Tester une livraison complète, puis une situation où le train ne peut pas venir.
- Prévoir les réparations et le ravitaillement des avant-postes.

### Étape 6 — Construire le tableau de bord
- Définir les signaux standardisés envoyés par chaque secteur.
- Créer les voyants et panneaux de chaque rubrique.
- Afficher les alertes prioritaires et les demandes non satisfaites.
- Vérifier que le tableau de bord reste compréhensible lorsque la base grandit.

### Étape 7 — Fiabiliser et tester l'autonomie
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
- Les alertes permettent d'identifier rapidement une panne.
- L'énergie dispose d'une marge suffisante et d'une solution de secours adaptée.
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
- Technologies et types de tourelles utilisés pour les défenses.
- Présentation finale du tableau de bord.
- Niveau de réserve souhaité pour chaque ressource critique.

## 7. Règle de travail du projet

Avancer progressivement, un système à la fois :
1. Discuter et définir le fonctionnement.
2. Le dimensionner avec le calculateur lorsque c'est pertinent.
3. Le construire dans la partie.
4. Le tester dans des conditions normales et en situation de panne.
5. Noter ce qui fonctionne et ce qui doit être amélioré.
6. Mettre à jour ce document avant de passer à l'étape suivante.

**Notre priorité n'est pas d'avoir la plus grande base le plus vite possible. Notre priorité est de construire une base organisée, extensible et fiable, qui continue à tourner pendant que nous sommes sur les autres planètes.**

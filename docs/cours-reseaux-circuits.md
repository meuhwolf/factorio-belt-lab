# Formation Factorio — Réseaux de circuits

Ces cours sont conçus pour être lus même sans avoir Factorio sous la main. Les exemples sont théoriques et pourront être reproduits dans le jeu plus tard.

## Cours 1 — Les bases des réseaux de circuits

Un réseau de circuits permet aux machines de partager des informations pour prendre des décisions : surveiller des coffres, commander des bras, piloter des pompes, gérer des trains ou afficher des alertes.

### Fils rouge et vert
- Les fils rouge et vert transportent des signaux.
- Ce sont deux réseaux indépendants : leurs signaux ne se mélangent pas.
- Les équipements reliés au même réseau partagent les informations qu'ils transmettent.

### Les signaux
Un signal est une information associée à une valeur numérique. Par exemple, un coffre transmet `Fer = 100`. Un autre coffre relié au même réseau transmet `Fer = 250` : le réseau voit alors `Fer = 350`.

**À retenir :** le réseau transmet des nombres. Il ne déplace pas les objets et ne modifie pas le contenu des coffres.

## Cours 2 — Comprendre les signaux

Les signaux peuvent représenter des objets, des fluides, des couleurs, des lettres ou des symboles. Ils sont accompagnés d'une valeur numérique.

| Équipement | Signal transmis |
|---|---:|
| Coffre A | Fer = 100 |
| Coffre B | Fer = 250 |
| Total réseau | Fer = 350 |

Les signaux de même type provenant de plusieurs équipements connectés au même réseau s'additionnent. Fer et Cuivre restent deux signaux distincts.

**À retenir :** rouge et vert sont séparés ; dans un même réseau, les valeurs d'un même signal s'additionnent.

## Cours 3 — Les deux combinators essentiels

### Combinator de décision (Decider)

Il teste une condition sur les signaux reçus. Si elle est vraie, il transmet le ou les signaux configurés en sortie.

Exemple : `Fer < 100 → Signal vert = 1`.

| Stock de fer | Condition vraie ? | Sortie |
|---:|---|---|
| 50 | Oui | Signal vert = 1 |
| 99 | Oui | Signal vert = 1 |
| 100 | Non | Aucun signal |
| 800 | Non | Aucun signal |

### Combinator arithmétique (Arithmetic)

Il effectue un calcul sur les signaux : addition, soustraction, multiplication, division, modulo, etc.

Exemple : `Fer + Cuivre → Signal A`. Avec 200 fers et 100 cuivres, Signal A vaut 300.

**À retenir :** le combinator de décision vérifie une condition ; l'arithmétique calcule une valeur.

## Cours 4 — Each, Anything et Everything

Les sélecteurs du jeu s'appellent `Each`, `Anything` et `Everything`. « ANY » était une façon raccourcie de dire « n'importe lequel » ; le nom affiché dans Factorio est bien `Anything`.

### Each — chaque signal séparément

`Each > 100 → Each` teste chaque type de signal séparément et transmet ceux qui satisfont la condition.

| Signal reçu | Valeur | Résultat |
|---|---:|---|
| Fer | 200 | Transmis |
| Cuivre | 50 | Ignoré |
| Charbon | 800 | Transmis |

### Anything — au moins un signal

`Anything < 100 → Signal rouge = 1` : la condition est vraie si au moins un signal correspondant satisfait le test. Ici, le cuivre vaut 50 : le signal rouge est envoyé.

### Everything — tous les signaux

`Everything > 100 → Signal vert = 1` : la condition est vraie seulement si tous les signaux concernés satisfont le test. Ici, elle est fausse à cause du cuivre.

**Important :** ces sélecteurs ont un comportement précis selon qu'ils sont utilisés en entrée ou en sortie du combinator. Les cas avancés seront détaillés dans un prochain cours.


## Cours 5 — Les conditions et les comparateurs

Le combinator de décision permet de comparer un signal à une valeur ou à un autre signal. Les opérateurs disponibles comprennent :

| Opérateur | Signification | Exemple |
|---|---|---|
| `=` | Égal à | Fer = 500 |
| `≠` | Différent de | Fer ≠ 500 |
| `>` | Supérieur à | Fer > 500 |
| `<` | Inférieur à | Fer < 500 |
| `≥` | Supérieur ou égal | Fer ≥ 500 |
| `≤` | Inférieur ou égal | Fer ≤ 500 |

### Exemple — surveiller un stock

Un coffre transmet son contenu au réseau. Un combinator de décision configuré avec `Fer < 500` peut envoyer `Signal vert = 1` lorsque le stock de fer est inférieur à 500.

| Stock de fer | Condition `Fer < 500` | Sortie |
|---:|---|---|
| 350 | Vraie | Signal vert = 1 |
| 500 | Fausse | Aucun signal |
| 700 | Fausse | Aucun signal |

**À retenir :** une condition vraie déclenche la sortie configurée ; une condition fausse ne la déclenche pas.

## Cours 6 — Contrôler les bras mécaniques avec les circuits

Un bras mécanique peut être relié à un réseau rouge ou vert et recevoir une condition logique. Le coffre surveillé doit transmettre son contenu au même réseau pour que le circuit connaisse son stock.

### Exemple — arrêter le remplissage d'un coffre

On veut garder environ 500 plaques de fer dans un coffre.

1. Le coffre transmet son contenu au réseau.
2. Le bras mécanique est connecté au même réseau.
3. Dans les paramètres du bras, on active le contrôle par réseau et on choisit `Fer < 500`.

| Stock dans le coffre | Condition | Bras |
|---:|---|---|
| 350 | Vraie | Autorisé |
| 499 | Vraie | Autorisé |
| 500 | Fausse | Désactivé |
| 700 | Fausse | Désactivé |

Le bras peut aussi avoir un filtre d'objet. Le filtre choisit ce qu'il peut prendre ; la condition du réseau décide quand il peut fonctionner. Ces deux réglages sont complémentaires.

**À retenir :** le circuit envoie une information de commande. Il ne déplace pas lui-même les objets : c'est le bras mécanique qui effectue le transfert.

### Applications possibles

- Limiter la quantité d'un objet dans un coffre.
- Arrêter une production lorsque le stock est suffisant.
- Déclencher une alerte lorsque le stock devient trop faible.
- Réguler l'alimentation d'une chaîne de fabrication.



## Cours 11 — Les afficheurs numériques et les panneaux de contrôle

L'objectif est de rendre les informations de l'usine faciles à lire : stocks, production, trains, énergie et alertes.

### Le principe d'un afficheur

Un afficheur reçoit un signal du réseau logique et peut présenter une information. Par exemple, un coffre peut transmettre `Fer = 2500`.

**Attention :** un panneau d'affichage (*Display Panel*) ne transforme pas automatiquement le contenu d'un coffre en grand compteur numérique. Il permet notamment d'afficher une icône et un texte avec des conditions. Pour présenter des quantités variables sous forme de chiffres, il faut prévoir un montage adapté avec les signaux et les afficheurs, ou utiliser un mod dédié selon le résultat recherché.

### Afficher plusieurs ressources

On peut organiser plusieurs informations dans un panneau de contrôle :

| Ressource | Signal d'exemple |
|---|---:|
| Fer | 12 500 |
| Cuivre | 8 200 |
| Charbon | 4 800 |
| Acier | 1 250 |

Chaque valeur provient d'un signal différent. Les afficheurs doivent être connectés au réseau approprié et configurés pour montrer l'information voulue.

### Messages et alertes conditionnels

Un panneau peut présenter des messages selon des conditions, par exemple :
- « Stock de fer suffisant »
- « Stock de cuivre faible »
- « Station de minerai disponible »
- « Alerte : manque d'énergie »

Les conditions peuvent être liées aux signaux reçus. Lorsque plusieurs messages conditionnels sont configurés, l'ordre des conditions compte : le panneau affiche le premier message correspondant.

### Projet de centre de contrôle

Un centre de contrôle peut regrouper :
- Un indicateur pour chaque grande ressource.
- Des alertes de production.
- Un suivi des stations ferroviaires.
- Un indicateur d'énergie.
- Un suivi des ressources par planète.

### Récapitulatif des équipements

| Équipement | Fonction |
|---|---|
| Lampe | Indicateur lumineux |
| Panneau d'affichage | Icône et message conditionnel |
| Combinator | Calcule ou prend une décision |
| Réseau logique | Transporte les informations |

**À retenir :** les panneaux rendent les états de l'usine lisibles, tandis que les combinators préparent et traitent les signaux qui les pilotent.

---
title: "Les structures de données en Python"
subtitle: "Cours complet : fondamentaux, entretiens et QCM"
lang: fr
---

# PARTIE 1 — Fondamentaux

> **Comment lire ce cours.** Les blocs Python d'une même partie se suivent : une classe définie plus haut peut être réutilisée plus bas. Les lignes `assert` sont des vérifications : `assert x == 3` signifie « à cet endroit, x vaut 3 ». Si c'était faux, Python s'arrêterait avec une erreur.

## 1.1 Qu'est-ce qu'une structure de données ?

Une **structure de données** est une façon d'**organiser** des données en mémoire pour pouvoir les utiliser efficacement. Elle répond à deux questions : comment les données sont-elles rangées, et quelles opérations peut-on faire dessus (et à quel coût) ?

**Analogie.** Vous avez 10 000 livres. En tas, les ajouter est instantané, mais en retrouver un est un cauchemar. Classés par ordre alphabétique, on les retrouve vite, mais chaque nouveau livre doit être placé au bon endroit. Aucune organisation n'est la meilleure pour tout : **on choisit selon les opérations les plus fréquentes**. C'est l'idée centrale de tout ce cours.

## 1.2 Pourquoi est-ce important ?

```python
emails = [f"user{i}@mail.com" for i in range(100_000)]

# Liste : Python compare les éléments un par un
assert "user99999@mail.com" in emails

# Ensemble (set) : Python calcule directement où chercher
emails_set = set(emails)
assert "user99999@mail.com" in emails_set
```

Les deux `in` s'écrivent pareil, mais le premier peut faire 100 000 comparaisons, le second environ une seule. Si on répète la recherche 100 000 fois, la différence se compte en milliards d'opérations.

## 1.3 Structure de données et algorithme

- Une **structure de données** est la manière de ranger (le meuble).
- Un **algorithme** est une suite d'étapes pour résoudre un problème (la méthode pour chercher dans le meuble).

Les deux sont liés : la recherche dichotomique (algorithme) n'est possible que sur des données triées et accessibles par indice (structure). L'algorithme de Dijkstra n'est rapide qu'avec une file de priorité.

## 1.4 Trois façons de classer les structures

**Linéaire ou non linéaire**

```text
Linéaire (une suite)        Non linéaire (hiérarchie ou réseau)

A -> B -> C -> D                 A                A --- B
                                / \               |     |
                               B   C              C --- D
                              arbre               graphe
```

Dans une structure linéaire, chaque élément a au plus un précédent et un suivant : liste, pile, file. Sinon elle est non linéaire : arbre, graphe.

**Statique ou dynamique**

- **Statique** : taille fixée à la création (un tableau en C : `int t[10]`).
- **Dynamique** : la taille évolue pendant l'exécution (la `list` de Python).

**Mutable ou immuable**

- **Mutable** : on peut modifier l'objet après sa création (`list`, `dict`, `set`, `bytearray`).
- **Immuable** : on ne peut pas ; toute « modification » crée un nouvel objet (`tuple`, `str`, `frozenset`, `int`, `bytes`).

```python
s = "chat"
identite_avant = id(s)
s = s + "on"                   # crée une NOUVELLE chaîne
assert id(s) != identite_avant

l = [1, 2]
identite_avant = id(l)
l.append(3)                    # modifie le MÊME objet
assert id(l) == identite_avant
```

`id(obj)` renvoie l'identité de l'objet, c'est-à-dire un numéro unique pendant sa durée de vie (son adresse mémoire dans CPython, l'interpréteur standard).

## 1.5 Mémoire, références et objets en Python

En Python, **tout est objet** et une variable n'est pas une boîte qui contient la valeur : c'est une **étiquette** (une référence) collée sur un objet.

```text
a = [1, 2]
b = a

a ----+
      +----> [1, 2]      un seul objet, deux étiquettes
b ----+
```

```python
a = [1, 2]
b = a            # pas de copie : deux noms pour le même objet
b.append(3)
assert a == [1, 2, 3]
assert a is b
```

Il en va de même pour les paramètres de fonction :

```python
def modifier(liste):
    liste.append(99)      # modifie l'objet de l'appelant

def reaffecter(liste):
    liste = [0]           # déplace seulement l'étiquette locale

x = [1]
modifier(x)
assert x == [1, 99]
reaffecter(x)
assert x == [1, 99]
```

Une liste ne contient pas les objets eux-mêmes mais **des références** vers eux. Quand plus aucune référence ne pointe vers un objet, CPython libère sa mémoire (comptage de références, complété par un ramasse-miettes pour les cycles).

## 1.6 La complexité algorithmique

**Le problème.** Mesurer en secondes dépend de la machine. On mesure plutôt **comment le nombre d'opérations grandit quand la taille `n` des données grandit**.

**Big O** donne une **borne supérieure** de cette croissance. On garde le terme dominant et on ignore les constantes : `3n² + 10n + 5` donne **O(n²)**.

| Notation | Nom | Exemple | n = 10 | n = 1 000 |
|---|---|---|---|---|
| O(1) | constante | lire `t[5]` | 1 | 1 |
| O(log n) | logarithmique | recherche dichotomique | ~3 | ~10 |
| O(n) | linéaire | parcourir une liste | 10 | 1 000 |
| O(n log n) | quasi linéaire | trier avec `sorted` | ~33 | ~10 000 |
| O(n²) | quadratique | deux boucles imbriquées | 100 | 1 000 000 |
| O(2ⁿ) | exponentielle | tous les sous-ensembles | 1 024 | ~10^301 |

**Intuition du log n :** à chaque étape, on divise le problème par 2. Un million d'éléments demande environ 20 étapes.

```python
def premier(t):                       # O(1)
    return t[0]

def recherche_dichotomique(t, x):     # O(log n), t doit être trié
    gauche, droite = 0, len(t) - 1
    while gauche <= droite:
        milieu = (gauche + droite) // 2
        if t[milieu] == x:
            return milieu
        if t[milieu] < x:
            gauche = milieu + 1       # on jette la moitié gauche
        else:
            droite = milieu - 1       # on jette la moitié droite
    return -1

def somme(t):                         # O(n)
    total = 0
    for v in t:
        total += v
    return total

def paires(t):                        # O(n²)
    return [(a, b) for a in t for b in t]

def sous_ensembles(t):                # O(n * 2^n)
    resultat = [[]]
    for v in t:
        resultat += [s + [v] for s in resultat]
    return resultat

assert premier([4, 5]) == 4
assert recherche_dichotomique([1, 3, 5, 7, 9], 7) == 3
assert somme([1, 2, 3]) == 6
assert len(paires([1, 2, 3])) == 9
assert len(sous_ensembles([1, 2, 3])) == 8
```

**Règles de calcul**

- Des blocs **à la suite** s'additionnent : O(n) + O(n²) = O(n²).
- Des boucles **imbriquées** se multiplient : n × m donne O(n·m).
- Deux entrées différentes gardent deux variables : O(n + m), pas O(n).
- Un appel caché compte : `x in liste` dans une boucle donne O(n²).

## 1.7 Complexité temporelle et spatiale

- **Temporelle** : nombre d'opérations.
- **Spatiale** : mémoire utilisée. En entretien, on précise en général la mémoire **auxiliaire** (en plus de l'entrée).

```python
def a_doublon_lent(t):      # temps O(n²), espace O(1)
    for i in range(len(t)):
        for j in range(i + 1, len(t)):
            if t[i] == t[j]:
                return True
    return False

def a_doublon_rapide(t):    # temps O(n) en moyenne, espace O(n)
    vus = set()
    for v in t:
        if v in vus:
            return True
        vus.add(v)
    return False

assert a_doublon_lent([1, 2, 1]) and a_doublon_rapide([1, 2, 1])
```

C'est le **compromis temps-mémoire** : on dépense de la mémoire pour gagner du temps.

La récursion consomme aussi de la mémoire : chaque appel en attente occupe la **pile d'appels**.

## 1.8 Meilleur cas, cas moyen, pire cas, amorti

Pour la recherche de `x` dans une liste de `n` éléments :

| Cas | Situation | Coût |
|---|---|---|
| Meilleur | `x` est en première position | O(1) |
| Moyen | `x` est quelque part au hasard (environ n/2) | O(n) |
| Pire | `x` est à la fin ou absent | O(n) |

- Big O n'est **pas synonyme** de « pire cas » : c'est une borne supérieure, qu'on peut appliquer à n'importe quel cas. Par usage, sans précision, on parle souvent du pire cas.
- **Complexité amortie** : coût moyen par opération sur une **longue suite** d'opérations. `list.append` est parfois en O(n) (agrandissement) mais O(1) amorti.

**Question d'entretien.** *« Un algorithme en O(n) est-il toujours plus rapide qu'un algorithme en O(n²) ? »*
Non. Big O décrit la croissance pour de grandes tailles et ignore les constantes. Pour de petits `n`, un O(n²) simple peut gagner : c'est pourquoi le tri de Python (Timsort, puis sa variante Powersort) utilise un tri par insertion sur les petits segments.

# PARTIE 2 — Structures de données natives de Python

## 2.1 Lists (`list`)

**C'est quoi ?** Une collection **ordonnée**, **mutable**, qui accepte les doublons et des types mélangés.

**Pourquoi existe-t-elle ?** Pour stocker une suite d'éléments dont on ne connaît pas la taille à l'avance, avec un accès direct par position.

**Comment fonctionne-t-elle ?** Une `list` est un **tableau dynamique** (et non une liste chaînée). C'est un bloc contigu de références.

```text
taille = 3, capacité = 4

indice      0       1       2       3
         +-------+-------+-------+-------+
         |  ref  |  ref  |  ref  | libre |
         +---|---+---|---+---|---+-------+
             v       v       v
            10      20      30
```

- `t[i]` : adresse = début + i × taille d'une référence. Calcul immédiat, donc O(1).
- `append` : s'il reste de la place, on écrit. Sinon on alloue un bloc plus grand (avec une marge) et on recopie les références : O(n), mais rare, donc **O(1) amorti**.
- `insert(0, x)` : il faut décaler tous les éléments : O(n).

**Analogie.** Une rangée de casiers numérotés : on ouvre directement le n° 57, mais insérer un casier au début oblige à tous les déplacer.

**Implémentation Python**

```python
notes = [12, 15, 9]
notes.append(18)              # ajoute à la fin
notes.insert(1, 14)           # insère à l'indice 1
notes.extend([7, 11])         # ajoute plusieurs éléments
assert notes == [12, 14, 15, 9, 18, 7, 11]

assert notes.pop() == 11      # retire le dernier
assert notes.pop(0) == 12     # retire le premier (coûteux)
notes.remove(15)              # retire la 1re occurrence de la VALEUR 15
assert notes == [14, 9, 18, 7]

assert notes.index(18) == 2
assert notes.count(9) == 1
notes.sort()                  # trie sur place, renvoie None
assert notes == [7, 9, 14, 18]
notes.reverse()
assert notes == [18, 14, 9, 7]
assert sorted(notes) == [7, 9, 14, 18]   # nouvelle liste
assert notes[1:3] == [14, 9]             # tranche : copie

carres = [x * x for x in range(6) if x % 2 == 0]   # compréhension
assert carres == [0, 4, 16]

mots = ["banane", "kiwi", "pomme"]
assert sorted(mots, key=len) == ["kiwi", "pomme", "banane"]
```

Pour voir la sur-allocation :

```python
import sys
t, tailles = [], set()
for i in range(50):
    t.append(i)
    tailles.add(sys.getsizeof(t))   # octets occupés par la liste
assert len(tailles) < 50            # pas une réallocation à chaque ajout
```

**Complexité**

| Opération | Temps |
|---|---|
| `t[i]`, `t[i] = v`, `len(t)` | O(1) |
| `append`, `pop()` | O(1) amorti |
| `insert(i, x)`, `pop(i)` | O(n - i), soit O(n) au début |
| `remove`, `index`, `count`, `x in t` | O(n) |
| tranche de longueur k | O(k) |
| `sort` | O(n log n), O(n) si déjà triée |

Mémoire : O(n).

**Quand l'utiliser ?** Suite ordonnée, accès par indice, ajouts à la fin, pile.

**Avantages** : souple, accès O(1), nombreuses méthodes. **Inconvénients** : recherche O(n), insertion ou retrait au début O(n).

**Erreurs fréquentes**

```python
# 1. [[0] * 3] * 2 répète la MÊME sous-liste
faux = [[0] * 3] * 2
faux[0][0] = 1
assert faux == [[1, 0, 0], [1, 0, 0]]
juste = [[0] * 3 for _ in range(2)]
juste[0][0] = 1
assert juste == [[1, 0, 0], [0, 0, 0]]

# 2. sort() renvoie None
assert [2, 1].sort() is None

# 3. Modifier une liste pendant qu'on la parcourt saute des éléments
n = [2, 4, 5]
for v in n:
    if v % 2 == 0:
        n.remove(v)
assert n == [4, 5]                        # 4 a été sauté
n = [v for v in [2, 4, 5] if v % 2 != 0]  # bonne méthode
assert n == [5]

# 4. Argument par défaut mutable : créé une seule fois
def mauvais(x, acc=[]):
    acc.append(x)
    return acc

mauvais(1)
assert mauvais(2) == [1, 2]

def bon(x, acc=None):
    acc = [] if acc is None else acc
    acc.append(x)
    return acc
```

**Comparaison.** Contrairement au `tuple`, elle est mutable ; contrairement au `set`, elle garde l'ordre et les doublons.

**Question d'entretien.** *« Pourquoi `append` est-il en O(1) alors qu'il faut parfois tout recopier ? »*
Parce que Python réserve de la place en plus, proportionnellement à la taille. Les recopies deviennent de plus en plus rares, et leur coût total sur n ajouts reste proportionnel à n : en moyenne, O(1) par ajout.

## 2.2 Tuples (`tuple`)

**C'est quoi ?** Une suite ordonnée et **immuable**.

**Pourquoi ?** Pour garantir qu'un groupe de valeurs ne changera pas, et pour pouvoir l'utiliser comme clé de dictionnaire.

**Fonctionnement.** Tableau de références de taille fixe : pas de marge de croissance, donc un peu plus compact qu'une liste.

**Analogie.** Les coordonnées GPS d'un lieu, ou une date de naissance : un tout qu'on ne modifie pas case par case.

**Implémentation Python**

```python
point = (3, 4)
x, y = point                  # déballage (unpacking)
assert x == 3 and y == 4

assert type((5)) is int       # les parenthèses seules ne suffisent pas
assert type((5,)) is tuple    # c'est la virgule qui fait le tuple

premier, *reste = (1, 2, 3)
assert reste == [2, 3]

distances = {(0, 0): 0, (3, 4): 5}    # tuple comme clé
assert distances[point] == 5

t = (1, [2, 3])
t[1].append(4)                # permis : la liste interne reste mutable
assert t == (1, [2, 3, 4])
try:
    t[0] = 9                  # interdit : on ne change pas les références
except TypeError:
    pass

from collections import namedtuple
Point = namedtuple("Point", "x y")    # tuple avec champs nommés
assert Point(1, 2).y == 2
```

**Méthodes** : seulement `count` et `index`.

**Complexité** : accès O(1) ; recherche O(n) ; concaténation O(n + m), car un nouveau tuple est créé. Mémoire O(n).

**Quand ?** Retourner plusieurs valeurs, clés composées, données fixes.

**Avantages** : protège contre les modifications, hashable si son contenu l'est. **Inconvénients** : toute évolution exige un nouveau tuple.

**Erreurs fréquentes** : oublier la virgule de `(5,)` ; croire que le contenu est gelé en profondeur.

**List vs Tuple.** Liste : collection qui évolue, éléments souvent de même nature. Tuple : enregistrement fixe, chaque position ayant un sens (`(nom, âge)`).

**Question d'entretien.** *« Un tuple est-il toujours hashable ? »*
Non. Il l'est seulement si tous ses éléments le sont. `hash((1, [2]))` lève une `TypeError`.

## 2.3 Hachage et fonctionnement interne du dictionnaire

Cette notion explique `dict`, `set` et `frozenset` : il faut la maîtriser avant eux.

**Le problème.** Comment retrouver un élément sans tout parcourir ? **Idée :** calculer son emplacement à partir de sa valeur.

Une **fonction de hachage** transforme un objet en entier. On en déduit une case dans un tableau :

```text
"alice" --hash()--> 9582347... --% 8--> case 3

case    0     1     2       3       4     5      6     7
      +-----+-----+-----+---------+-----+------+-----+-----+
      |     |     |     | alice:25|     |bob:31|     |     |
      +-----+-----+-----+---------+-----+------+-----+-----+
```

**Analogie.** Au vestiaire, votre numéro de ticket mène directement au bon cintre.

**Collision.** Deux clés différentes peuvent viser la même case : c'est inévitable, car il y a plus de clés possibles que de cases. Deux grandes solutions :

- **Chaînage** : chaque case contient une liste de paires.
- **Adressage ouvert** : on essaie une autre case selon une règle. **CPython utilise cette méthode** (avec une séquence de sondage qui mélange les bits du hash).

Quand la table est remplie à environ 2/3, elle est **redimensionnée** et les clés sont replacées : c'est le rehachage, en O(n), rare.

**Détail CPython.** Le dictionnaire est « compact » : un tableau d'indices pointe vers un tableau d'entrées remplies dans l'ordre d'arrivée. C'est pourquoi l'ordre d'insertion est conservé (garanti par le langage depuis Python 3.7).

**Pourquoi les clés doivent-elles être hashables ?** Un objet hashable a un hash **stable** pendant sa vie, et respecte la règle : **si `a == b`, alors `hash(a) == hash(b)`**. Si une clé mutable changeait après insertion, son hash changerait et on la chercherait dans la mauvaise case : elle serait « perdue ».

```python
assert hash(1) == hash(1.0) == hash(True)
d = {1: "a"}
d[True] = "b"                 # True == 1 : c'est la même clé
d[1.0] = "c"
assert d == {1: "c"}

try:
    {[1, 2]: "x"}             # une liste n'est pas hashable
except TypeError:
    pass
```

Note : le hash des chaînes change d'une exécution à l'autre (protection contre les attaques par collisions). Ne l'enregistrez pas dans un fichier.

L'implémentation manuelle d'une table de hachage est en section 3.11.

## 2.4 Dictionaries (`dict`)

**C'est quoi ?** Une collection de paires **clé → valeur**, aux clés uniques.

**Pourquoi ?** Pour retrouver une information par un identifiant (nom, matricule) plutôt que par une position.

**Fonctionnement.** Table de hachage (section 2.3). **Analogie :** un répertoire téléphonique où le nom mène directement au numéro.

**Implémentation Python**

```python
ages = {"alice": 25, "bob": 31}
ages["carla"] = 22                  # ajout
ages["bob"] = 32                    # mise à jour
assert ages["alice"] == 25          # KeyError si la clé est absente
assert ages.get("zoe") is None      # pas d'erreur
assert ages.get("zoe", 0) == 0
assert "bob" in ages                # teste les CLÉS

for nom, age in ages.items():       # aussi : keys(), values()
    assert isinstance(nom, str)

assert ages.pop("carla") == 22
del ages["bob"]
ages.update({"dan": 40})
assert ages.setdefault("eve", 18) == 18   # insère seulement si absente
assert ages | {"alice": 26} == {"alice": 26, "dan": 40, "eve": 18}

carres = {n: n * n for n in range(4)}     # compréhension
assert carres[3] == 9
```

Deux outils indispensables :

```python
from collections import defaultdict, Counter

groupes = defaultdict(list)     # valeur par défaut : liste vide
for mot in ["ami", "arbre", "bus"]:
    groupes[mot[0]].append(mot)
assert groupes["a"] == ["ami", "arbre"]

c = Counter("abracadabra")      # compte les occurrences
assert c["a"] == 5
assert c.most_common(1) == [("a", 5)]
```

**Complexité**

| Opération | Moyenne | Pire cas |
|---|---|---|
| lire, écrire, supprimer, `in` | O(1) | O(n) |
| parcourir | O(n) | O(n) |

Le pire cas arrive si beaucoup de clés entrent en collision. L'insertion est O(1) amortie. Mémoire O(n), plus élevée qu'une liste.

**Quand ?** Index, comptage, cache, regroupement, représentation d'un graphe.

**Avantages** : accès très rapide par clé. **Inconvénients** : mémoire, pas de recherche par valeur rapide, pas de tri automatique par clé.

**Erreurs fréquentes** : `d[cle]` sur une clé absente ; ajouter ou supprimer des clés pendant le parcours (`RuntimeError`, parcourez `list(d)`) ; `dict.fromkeys(cles, [])` qui partage une seule liste.

**Question d'entretien.** *« Comment un dictionnaire trouve-t-il une valeur en O(1) ? »*
Il calcule le hash de la clé, en déduit une case, puis vérifie avec `==` que la clé trouvée est la bonne. En cas de collision, il sonde d'autres cases. Comme la table reste peu remplie, le nombre d'essais reste petit en moyenne.

## 2.5 Sets (`set`)

**C'est quoi ?** Une collection **non ordonnée** d'éléments **uniques** et hashables.

**Pourquoi ?** Pour répondre vite à « cet élément est-il présent ? » et éliminer les doublons.

**Fonctionnement.** Une table de hachage qui ne stocke que des clés.

```text
{"a", "b", "c"}  ->  [ . | "c" | . | "a" | . | . | "b" | . ]
                     pas d'indice, pas d'ordre garanti
```

**Analogie.** La liste d'invités à l'entrée d'une soirée : on veut seulement savoir si le nom y est.

**Implémentation Python**

```python
a = {1, 2, 3}
b = {3, 4}
assert a | b == {1, 2, 3, 4}     # union
assert a & b == {3}              # intersection
assert a - b == {1, 2}           # différence
assert a ^ b == {1, 2, 4}        # différence symétrique
assert {1, 2} <= a               # sous-ensemble

a.add(10)
a.remove(10)                     # KeyError si absent
a.discard(999)                   # silencieux si absent

assert type({}) is dict          # {} est un dictionnaire !
assert type(set()) is set        # ensemble vide

t = [3, 1, 3, 2, 1]
assert set(t) == {1, 2, 3}
assert list(dict.fromkeys(t)) == [3, 1, 2]   # dédoublonne en gardant l'ordre
```

**Complexité** : `add`, `remove`, `in` en O(1) moyen, O(n) pire cas ; union O(n + m) ; intersection O(min(n, m)) en moyenne. Mémoire O(n).

**Quand ?** Détection de doublons, éléments déjà visités, comparaisons de groupes.

**Avantages** : appartenance rapide, opérations mathématiques. **Inconvénients** : pas d'indexation, pas de doublons, éléments hashables seulement.

**Erreurs fréquentes** : écrire `{}` pour un set vide ; compter sur l'ordre ; faire `set("abc")` en attendant `{"abc"}`.

**List vs Set.** La liste répond à « quel est le 3e ? », le set à « est-il là ? ».

**Dictionary vs Set.** Même mécanisme de hachage ; le `dict` associe une valeur à chaque clé, le `set` ne garde que la clé. Le `dict` conserve l'ordre d'insertion, pas le `set`.

**Question d'entretien.** *« Trouver les éléments communs à deux grandes listes ? »*
`set(a) & set(b)`, en O(n + m) en moyenne, au lieu de O(n·m) avec deux boucles.

## 2.6 Frozensets (`frozenset`)

**C'est quoi ?** Un `set` **immuable**.

**Pourquoi ?** Un `set` n'est pas hashable : il ne peut ni être une clé, ni appartenir à un autre set.

**Fonctionnement.** Même table de hachage, figée après création. **Analogie :** une liste d'invités imprimée et scellée.

```python
paire = frozenset({"Casa", "Rabat"})
distances = {paire: 87}
assert distances[frozenset({"Rabat", "Casa"})] == 87   # ordre indifférent

groupes = {frozenset({1, 2}), frozenset({2, 1})}
assert len(groupes) == 1
assert paire & {"Casa"} == {"Casa"}
assert not hasattr(paire, "add")
```

**Opérations et complexité** : toutes les opérations de lecture du `set` (`in` en O(1) moyen, union, intersection). Pas de `add` ni `remove`.

**Quand ?** Clé représentant un groupe sans ordre (arête non orientée, ensemble de permissions).

**Avantages** : hashable, sûr. **Inconvénients** : non modifiable. **Erreur fréquente** : `frozenset("ab")` donne les lettres, pas la chaîne entière.

**Comparaison.** `tuple` : immuable **ordonné** avec doublons ; `frozenset` : immuable **sans ordre** ni doublons.

**Question d'entretien.** *« Comment faire un ensemble d'ensembles ? »* Avec des `frozenset` à l'intérieur.

## 2.7 Strings (`str`)

**C'est quoi ?** Une suite **immuable** de caractères Unicode.

**Pourquoi ?** Représenter du texte de façon fiable et utilisable comme clé.

**Fonctionnement.** CPython stocke les caractères de façon contiguë, sur 1, 2 ou 4 octets selon le caractère le plus « large » de la chaîne. L'accès `s[i]` est donc O(1).

```text
s = "Python"
     P    y    t    h    o    n
     0    1    2    3    4    5
    -6   -5   -4   -3   -2   -1
```

**Analogie.** Un texte gravé : pour changer une lettre, on grave une nouvelle plaque.

**Implémentation Python**

```python
s = "  Bonjour le monde  "
propre = s.strip()
assert propre.lower() == "bonjour le monde"
assert propre.split() == ["Bonjour", "le", "monde"]
assert "-".join(["a", "b"]) == "a-b"
assert propre.replace("monde", "Maroc") == "Bonjour le Maroc"
assert propre.find("zz") == -1          # index() lèverait ValueError
assert propre.startswith("Bon")
assert propre[::-1] == "ednom el ruojnoB"
assert f"{3.14159:.2f}" == "3.14"
assert ord("a") == 97 and chr(98) == "b"

# Construire une grande chaîne : accumuler puis joindre
morceaux = [str(i) for i in range(5)]
assert "".join(morceaux) == "01234"
```

**Complexité** : accès O(1) ; concaténation O(n + m) ; tranche O(k) ; recherche d'une sous-chaîne O(n·m) au pire en théorie, généralement proche de O(n) en pratique. Mémoire O(n).

**Quand ?** Tout texte. Pour des modifications répétées, travaillez sur une liste de caractères puis `join`.

**Avantages** : sûr, hashable, méthodes riches. **Inconvénients** : chaque transformation crée une copie.

**Erreurs fréquentes** : faire `s.upper()` sans récupérer le résultat ; concaténer avec `+=` en boucle (potentiellement O(n²), même si CPython optimise certains cas) ; `s[0] = "x"` (`TypeError`).

**Comparaison.** Comme un tuple de caractères (immuable, indexable), mais plus compact et avec des méthodes de texte ; `x in s` cherche une **sous-chaîne**.

**Question d'entretien.** *« Vérifier que deux mots sont des anagrammes ? »*
`Counter(a) == Counter(b)`, en O(n). Trier les deux mots marche aussi, en O(n log n).

## 2.8 `==` contre `is`

- `==` : les **valeurs** sont-elles égales ?
- `is` : est-ce **le même objet** ?

```python
a = [1, 2]
b = [1, 2]
assert a == b
assert a is not b
x = None
assert x is None          # la bonne façon de tester None
```

Piège : CPython réutilise certains objets (petits entiers de -5 à 256, certaines chaînes). `is` peut alors sembler fonctionner sur des valeurs : c'est un détail d'implémentation, **ne comparez jamais des nombres ou des chaînes avec `is`**.

## 2.9 Copie superficielle et copie profonde

**Le problème.** `b = a` ne copie rien. Et une copie « simple » ne copie que le premier niveau.

```text
original = [[1, 2], [3]]

Superficielle : nouvelle liste externe, MÊMES sous-listes
original ---> [ ref, ref ]
                 |    |
                 v    v
               [1,2] [3]
                 ^    ^
                 |    |
copie    ---> [ ref, ref ]

Profonde : tout est recopié, récursivement
```

```python
import copy

original = [[1, 2], [3]]
superficielle = copy.copy(original)     # ou original.copy(), original[:]
profonde = copy.deepcopy(original)

original[0].append(99)
original.append([4])

assert superficielle == [[1, 2, 99], [3]]   # sous-liste partagée
assert profonde == [[1, 2], [3]]            # totalement indépendante
```

`copy` coûte O(n) pour n éléments au premier niveau ; `deepcopy` coûte proportionnellement à **tous** les objets atteints, et gère les références circulaires.

**Question d'entretien.** *« Quand une copie superficielle suffit-elle ? »*
Quand les éléments sont immuables (nombres, chaînes, tuples d'immuables), ou quand on veut volontairement les partager.

# PARTIE 3 — Structures de données classiques

**Théorie et implémentation.** Une « pile » ou une « file » est un **type abstrait** : il décrit un comportement. `list`, `deque` ou une liste chaînée sont des **implémentations** possibles de ce comportement.

## 3.1 Array (tableau)

**C'est quoi ?** Des éléments **de même type**, rangés dans des cases **contiguës** et numérotées.

**Pourquoi ?** Pour accéder instantanément à n'importe quel élément.

```text
adresse   1000   1004   1008   1012
         +------+------+------+------+
valeur   |  10  |  20  |  30  |  40  |
         +------+------+------+------+
indice      0      1      2      3

adresse(i) = 1000 + i * 4
```

**Analogie.** Les maisons numérotées et identiques d'une rue droite.

**Fonctionnement et opérations.** Lire et écrire par indice : O(1). Insérer au milieu : il faut décaler, O(n). Un array théorique est de taille fixe.

**Implémentation Python.** `array.array` stocke les valeurs elles-mêmes (compact), contrairement à `list` qui stocke des références.

```python
from array import array

a = array("i", [10, 20, 30])    # "i" : entiers signés
a.append(40)                    # array.array est dynamique
assert a[2] == 30
try:
    a.append("x")
except TypeError:
    pass

class TableauFixe:
    def __init__(self, capacite):
        self.data = [None] * capacite
        self.taille = 0

    def inserer(self, i, v):
        if self.taille == len(self.data):
            raise OverflowError("tableau plein")
        if not 0 <= i <= self.taille:
            raise IndexError(i)
        for j in range(self.taille, i, -1):   # décalage vers la droite
            self.data[j] = self.data[j - 1]
        self.data[i] = v
        self.taille += 1

tf = TableauFixe(3)
tf.inserer(0, "b")
tf.inserer(0, "a")
assert tf.data == ["a", "b", None]
```

**Complexité** : accès O(1), recherche O(n) (O(log n) si trié), insertion et suppression O(n). Mémoire O(n).

**Avantages** : accès rapide, compacité, bonne localité pour le cache du processeur. **Limites** : insertions coûteuses, type unique.

**Quand ?** Grands volumes numériques, images, buffers. (Pour le calcul scientifique, on utilise NumPy.)

**Comparaison.** `list` = tableau dynamique de références ; `array` = tableau dynamique de valeurs typées.

**Question d'entretien.** *« Pourquoi l'accès à un tableau est-il en O(1) ? »* Parce que l'adresse se calcule par une multiplication et une addition, quelle que soit la taille.

## 3.2 Linked List (liste chaînée)

**C'est quoi ?** Des **nœuds** dispersés en mémoire ; chacun contient une valeur et une référence vers un autre nœud.

**Pourquoi ?** Pour insérer et supprimer **sans décaler** les autres éléments.

```text
head
 |
 v
[10 | *]--->[20 | *]--->[30 | None]
```

**Analogie.** Une chasse au trésor : chaque indice dit où se trouve le suivant.

**Fonctionnement.** Pas d'indice : pour atteindre le k-ième nœud, on suit k liens. En revanche, insérer après un nœud **qu'on tient déjà** ne demande que de changer deux liens.

```text
Insérer 15 après 10 :
[10]--->[20]           [10]    [20]
                          \    ^
                           v  /
                           [15]
```

**Trois variantes**

| Variante | Liens | Intérêt |
|---|---|---|
| Simple | `suivant` | économe en mémoire |
| Double | `precedent` et `suivant` | suppression O(1) d'un nœud connu |
| Circulaire | le dernier revient au premier | parcours en boucle |

**Question d'entretien.** *« Liste chaînée ou tableau ? »* Tableau pour l'accès par indice et la localité mémoire ; liste chaînée quand on insère ou supprime souvent à des endroits dont on possède déjà la référence.

## 3.3 Singly Linked List (simplement chaînée)

**C'est quoi / pourquoi ?** La version la plus simple : chaque nœud ne connaît que son successeur, ce qui suffit pour une pile ou une file.

```text
head                      tail
 |                         |
 v                         v
[A|*]---->[B|*]---->[C|None]
```

**Analogie.** Un train dont chaque wagon ne voit que celui de derrière.

```python
class Noeud:
    def __init__(self, valeur, suivant=None):
        self.valeur = valeur
        self.suivant = suivant

class ListeSimple:
    def __init__(self):
        self.head = None
        self.tail = None

    def ajouter_debut(self, v):          # O(1)
        self.head = Noeud(v, self.head)
        if self.tail is None:
            self.tail = self.head

    def ajouter_fin(self, v):            # O(1) grâce à tail
        n = Noeud(v)
        if self.head is None:
            self.head = self.tail = n
        else:
            self.tail.suivant = n
            self.tail = n

    def supprimer(self, v):              # O(n)
        prec, cur = None, self.head
        while cur:
            if cur.valeur == v:
                if prec:
                    prec.suivant = cur.suivant   # on contourne cur
                else:
                    self.head = cur.suivant
                if cur is self.tail:
                    self.tail = prec
                return True
            prec, cur = cur, cur.suivant
        return False

    def inverser(self):                  # O(n) temps, O(1) espace
        prec, cur = None, self.head
        self.tail = self.head
        while cur:
            suivant = cur.suivant        # 1. mémoriser la suite
            cur.suivant = prec           # 2. retourner la flèche
            prec, cur = cur, suivant     # 3. avancer
        self.head = prec

    def __iter__(self):
        cur = self.head
        while cur:
            yield cur.valeur             # donne les valeurs une à une
            cur = cur.suivant

l = ListeSimple()
for v in (2, 3, 4):
    l.ajouter_fin(v)
l.ajouter_debut(1)
assert list(l) == [1, 2, 3, 4]
l.supprimer(3)
l.inverser()
assert list(l) == [4, 2, 1]
```

**Lecture du code.** `Noeud` associe une valeur à un lien. `head` est le point d'entrée : le perdre, c'est perdre la liste. `__iter__` permet d'écrire `for v in l`.

**Complexité** : ajout au début ou à la fin (avec `tail`) O(1) ; retrait au début O(1) ; retrait à la fin O(n), car il faut retrouver l'avant-dernier ; recherche et accès O(n). Mémoire O(n), plus un lien par nœud.

**Avantages** : insertions en tête très rapides. **Limites** : pas de retour en arrière, mauvaise localité mémoire. **Applications** : piles, files, chaînage dans les tables de hachage.

**Comparaison.** Moins de mémoire que la double, mais suppression moins pratique.

**Question d'entretien.** *« Détecter une boucle dans une liste chaînée ? »* Algorithme de Floyd : un pointeur avance de 1, l'autre de 2 ; s'ils se rencontrent, il y a un cycle. O(n) temps, O(1) espace.

```python
def a_un_cycle(head):
    lent = rapide = head
    while rapide and rapide.suivant:
        lent = lent.suivant
        rapide = rapide.suivant.suivant
        if lent is rapide:
            return True
    return False

a, b, c = Noeud(1), Noeud(2), Noeud(3)
a.suivant, b.suivant = b, c
assert not a_un_cycle(a)
c.suivant = a
assert a_un_cycle(a)
```

## 3.4 Doubly Linked List (doublement chaînée)

**C'est quoi ?** Chaque nœud connaît son précédent et son suivant.

**Pourquoi ?** Pour supprimer un nœud donné en O(1) et parcourir dans les deux sens.

```text
None <--[A]<==>[B]<==>[C]--> None
```

**Analogie.** L'historique d'un navigateur : page précédente et page suivante.

**Fonctionnement.** Deux nœuds **sentinelles** (faux début, fausse fin) évitent tous les cas particuliers.

```python
class NoeudD:
    def __init__(self, valeur=None):
        self.valeur = valeur
        self.prec = None
        self.suiv = None

class ListeDouble:
    def __init__(self):
        self.debut, self.fin = NoeudD(), NoeudD()   # sentinelles
        self.debut.suiv, self.fin.prec = self.fin, self.debut

    def inserer_avant(self, repere, v):             # O(1)
        n = NoeudD(v)
        n.prec, n.suiv = repere.prec, repere
        repere.prec.suiv = n
        repere.prec = n
        return n

    def retirer(self, n):                           # O(1)
        n.prec.suiv = n.suiv
        n.suiv.prec = n.prec
        return n.valeur

    def valeurs(self):
        cur = self.debut.suiv
        while cur is not self.fin:
            yield cur.valeur
            cur = cur.suiv

ld = ListeDouble()
a = ld.inserer_avant(ld.fin, "A")
b = ld.inserer_avant(ld.fin, "B")
ld.inserer_avant(ld.fin, "C")
ld.retirer(b)
assert list(ld.valeurs()) == ["A", "C"]
```

**Complexité** : insertion et suppression à une position connue O(1) ; recherche O(n). Mémoire O(n), deux liens par nœud.

**Avantages** : flexibilité. **Limites** : plus de mémoire, plus de liens à maintenir. **Applications** : cache LRU, historique, lecteur de musique.

**Comparaison.** `collections.deque` est une liste doublement chaînée de **blocs** de 64 cases.

**Question d'entretien.** *« Pourquoi un cache LRU utilise-t-il cette structure ? »* Le dictionnaire donne le nœud en O(1), et la liste double permet de le déplacer en O(1).

## 3.5 Circular Linked List (circulaire)

**C'est quoi / pourquoi ?** Le dernier nœud pointe vers le premier : idéal quand on fait un **tour de rôle** sans fin.

```text
  +--> [A] ---> [B] ---> [C] --+
  |                            |
  +----------------------------+
```

**Analogie.** Des joueurs autour d'une table.

**Fonctionnement.** On garde seulement `tail` : `tail.suivant` est la tête, donc les deux bouts sont accessibles en O(1).

```python
class ListeCirculaire:
    def __init__(self):
        self.tail = None

    def ajouter(self, v):                 # à la fin, O(1)
        n = Noeud(v)
        if self.tail is None:
            n.suivant = n                 # seul : il pointe sur lui-même
        else:
            n.suivant = self.tail.suivant
            self.tail.suivant = n
        self.tail = n

    def tourner(self):                    # la tête devient la queue
        if self.tail:
            self.tail = self.tail.suivant

    def parcourir(self):                  # un seul tour
        if self.tail is None:
            return
        cur = self.tail.suivant
        while True:
            yield cur.valeur
            if cur is self.tail:
                break
            cur = cur.suivant

lc = ListeCirculaire()
for j in "ABC":
    lc.ajouter(j)
lc.tourner()
assert list(lc.parcourir()) == ["B", "C", "A"]
```

**Complexité** : ajout et rotation O(1) ; recherche O(n). Mémoire O(n).

**Avantages** : rotation naturelle. **Limites** : risque de boucle infinie sans condition d'arrêt. **Applications** : ordonnancement round-robin, jeux au tour par tour.

**Comparaison.** En Python, `deque.rotate` offre souvent la même chose plus simplement.

**Question d'entretien.** *« Comment arrêter le parcours ? »* En s'arrêtant quand on a traité `tail`, et non en attendant `None`.

## 3.6 Stack (Pile)

**C'est quoi ?** Une collection **LIFO** (*Last In, First Out*) : le dernier entré sort le premier.

**Pourquoi ?** Pour revenir à ce qu'on faisait juste avant.

```text
    push(C)            pop() -> C
       |                  ^
       v                  |
     | C |  <- sommet
     | B |
     | A |
     +---+
```

**Analogie.** Une pile d'assiettes.

**Fonctionnement et opérations** : `push` (empiler), `pop` (dépiler), `peek` (voir le sommet), `is_empty`.

```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, x):
        self._items.append(x)

    def pop(self):
        if not self._items:
            raise IndexError("pile vide")
        return self._items.pop()

    def peek(self):
        if not self._items:
            raise IndexError("pile vide")
        return self._items[-1]

    def is_empty(self):
        return not self._items

    def __len__(self):
        return len(self._items)

p = Stack()
p.push("A")
p.push("B")
assert p.peek() == "B"
assert p.pop() == "B" and len(p) == 1
```

**Complexité** : toutes les opérations en O(1) (amorti pour `push` avec une `list`). Mémoire O(n).

**Avantages** : très simple et rapide. **Limites** : seul le sommet est accessible.

**Applications** : pile d'appels, annuler (Ctrl+Z), parenthèses, DFS, évaluation d'expressions.

**Comparaison.** La file est l'inverse (FIFO).

**Question d'entretien.** *« Quel est le lien entre pile et récursion ? »* Chaque appel est empilé avec ses variables. On peut remplacer une récursion par une pile explicite pour éviter `RecursionError`.

## 3.7 Queue (File)

**C'est quoi ?** Une collection **FIFO** (*First In, First Out*).

**Pourquoi ?** Pour traiter les demandes dans leur ordre d'arrivée.

```text
sortie <--- [ A ][ B ][ C ] <--- entrée
dequeue      front      rear      enqueue
```

**Analogie.** La queue au guichet.

**Fonctionnement et opérations** : `enqueue` (entrer à l'arrière), `dequeue` (sortir de l'avant).

**Pourquoi éviter `list` ?** `list.pop(0)` décale tous les éléments restants : O(n). `deque.popleft()` ne déplace rien : O(1).

```text
list.pop(0) :  [A][B][C][D]  ->  [B][C][D]   3 éléments décalés
deque       :   seul le repère de début avance
```

```python
from collections import deque

class Queue:
    def __init__(self):
        self._items = deque()

    def enqueue(self, x):
        self._items.append(x)

    def dequeue(self):
        if not self._items:
            raise IndexError("file vide")
        return self._items.popleft()

    def __len__(self):
        return len(self._items)

f = Queue()
f.enqueue("A")
f.enqueue("B")
assert f.dequeue() == "A"
```

`queue.Queue` sert à la communication **entre threads** (fils d'exécution) : elle gère les verrous et peut bloquer en attendant un élément.

```python
import queue
import threading

q = queue.Queue()
recus = []

def consommateur():
    while True:
        tache = q.get()          # attend qu'une tâche arrive
        if tache is None:        # signal d'arrêt
            break
        recus.append(tache)

t = threading.Thread(target=consommateur)
t.start()
for i in range(3):
    q.put(i)
q.put(None)
t.join()                         # attend la fin du thread
assert recus == [0, 1, 2]
```

**Complexité** : O(1) par opération, mémoire O(n).

**Avantages** : équité. **Limites** : pas d'accès direct au milieu (conceptuellement). **Applications** : impressions, requêtes serveur, BFS.

**Comparaison.** `deque` pour les algorithmes, `queue.Queue` pour les threads, `asyncio.Queue` pour le code asynchrone.

**Question d'entretien.** *« Faire une file avec deux piles ? »* On empile dans `entree`. Pour sortir, si `sortie` est vide, on y transvase tout. Chaque élément est déplacé une fois : O(1) amorti.

```python
class FileDeuxPiles:
    def __init__(self):
        self.entree, self.sortie = [], []

    def enqueue(self, x):
        self.entree.append(x)

    def dequeue(self):
        if not self.sortie:
            while self.entree:
                self.sortie.append(self.entree.pop())
        return self.sortie.pop()      # IndexError si file vide

f = FileDeuxPiles()
f.enqueue(1)
f.enqueue(2)
assert f.dequeue() == 1
f.enqueue(3)
assert [f.dequeue(), f.dequeue()] == [2, 3]
```

## 3.8 Circular Queue (file circulaire)

**C'est quoi ?** Une file de **capacité fixe** sur un tableau dont la fin rejoint le début.

**Pourquoi ?** Pour réutiliser les cases libérées, sans décalage ni allocation.

```text
capacité 5, front = 3, taille = 3

indice   0     1     2     3     4
       +-----+-----+-----+-----+-----+
       |  E  |     |     |  C  |  D  |
       +-----+-----+-----+-----+-----+
                            ^ front
ordre logique : C, D, E
```

**Analogie.** Un tapis tournant de restaurant à sushis : les places libérées reviennent.

**Fonctionnement.** L'indice « boucle » grâce au modulo : `(front + taille) % capacité`.

```python
class FileCirculaire:
    def __init__(self, capacite):
        self.data = [None] * capacite
        self.front = 0
        self.taille = 0

    def enqueue(self, x):
        if self.taille == len(self.data):
            raise OverflowError("file pleine")
        arriere = (self.front + self.taille) % len(self.data)
        self.data[arriere] = x
        self.taille += 1

    def dequeue(self):
        if self.taille == 0:
            raise IndexError("file vide")
        x = self.data[self.front]
        self.data[self.front] = None
        self.front = (self.front + 1) % len(self.data)
        self.taille -= 1
        return x

fc = FileCirculaire(3)
for v in "ABC":
    fc.enqueue(v)
assert fc.dequeue() == "A"
fc.enqueue("D")                     # réutilise la case 0
assert fc.data == ["D", "B", "C"]
```

**Complexité** : O(1) par opération ; mémoire O(capacité).

**Avantages** : mémoire prévisible. **Limites** : capacité fixe. **Applications** : tampons audio et réseau.

**Comparaison.** `deque(maxlen=k)` est bornée aussi, mais **écrase** l'élément le plus ancien au lieu de refuser.

**Question d'entretien.** *« Comment distinguer pleine et vide ? »* En gardant la taille (comme ici) ; avec seulement `front` et `rear`, les deux cas se confondent, et il faut sacrifier une case.

## 3.9 Deque (file à double entrée)

**C'est quoi ?** On ajoute et retire **aux deux extrémités**.

**Pourquoi ?** Une seule structure pour servir de pile et de file.

```text
appendleft --->  [ A ][ B ][ C ]  <--- append
popleft    <---                   ---> pop
```

**Analogie.** Une file où l'on peut entrer et sortir par les deux bouts.

**Fonctionnement.** CPython : blocs de 64 cases doublement chaînés. Aucun décalage aux extrémités, mais atteindre le milieu demande de traverser des blocs.

```python
d = deque([2, 3])
d.appendleft(1)
d.append(4)
assert d.popleft() == 1 and d.pop() == 4
d.rotate(1)                      # rotation vers la droite
assert list(d) == [3, 2]

recents = deque(maxlen=3)        # ne garde que les 3 derniers
for i in range(5):
    recents.append(i)
assert list(recents) == [2, 3, 4]
```

**Complexité** : opérations aux extrémités O(1) ; `d[i]` au milieu O(n) ; recherche O(n). Mémoire O(n).

**Pourquoi préférer `deque` à `list` au début ?** `list.insert(0, x)` et `list.pop(0)` sont en O(n) ; `appendleft` et `popleft` sont en O(1).

**Avantages** : polyvalente. **Limites** : pas de tranches, accès central lent. **Applications** : BFS, fenêtre glissante, historique.

**Comparaison.** `list` reste meilleure pour l'accès aléatoire.

**Question d'entretien.** *« `deque` remplace-t-elle toujours `list` ? »* Non : dès qu'on indexe au milieu ou qu'on trie, `list` est plus adaptée.

## 3.10 Priority Queue (file de priorité)

**C'est quoi ?** On sort toujours l'élément **le plus prioritaire**, pas le plus ancien.

**Pourquoi ?** Pour obtenir rapidement le minimum d'un ensemble qui évolue.

```text
entrées : (3, "mail")  (1, "urgence")  (2, "appel")
sorties : urgence, puis appel, puis mail
```

**Analogie.** Les urgences d'un hôpital.

**Fonctionnement.** Généralement un **tas** (détaillé en 4.6) ; `heapq` fournit un tas-min sur une `list`.

```python
import heapq
from itertools import count

class FilePriorite:
    def __init__(self):
        self._tas = []
        self._ordre = count()          # départage les ex aequo

    def push(self, priorite, objet):
        heapq.heappush(self._tas, (priorite, next(self._ordre), objet))

    def pop(self):
        return heapq.heappop(self._tas)[2]

fp = FilePriorite()
fp.push(3, {"tache": "mail"})          # un dict n'est pas comparable
fp.push(1, {"tache": "urgence"})
fp.push(3, {"tache": "archive"})
assert fp.pop()["tache"] == "urgence"
assert fp.pop()["tache"] == "mail"     # même priorité : ordre d'arrivée
```

**Lecture du code.** Les tuples sont comparés élément par élément. Le compteur garantit que la comparaison n'atteint jamais l'objet.

**Complexité** : `push` et `pop` O(log n) ; voir le minimum (`tas[0]`) O(1) ; `heapify` O(n). Mémoire O(n).

**Avantages** : efficace. **Limites** : recherche d'un élément quelconque O(n). **Applications** : Dijkstra, A*, ordonnancement, top-k.

**Comparaison.** `queue.PriorityQueue` est la version pour les threads.

**Question d'entretien.** *« Pourquoi pas une liste triée ? »* L'insertion dans une liste triée est O(n) à cause du décalage ; dans un tas, elle est O(log n).

## 3.11 Hash Table (table de hachage)

**C'est quoi ?** Une structure clé → valeur qui calcule la position à partir de la clé. **Pourquoi ?** Accès moyen en O(1). **Analogie :** les casiers de courrier triés par code.

```text
Chaînage :
case 0 : []
case 1 : [("ab",1)] -> [("ba",2)]     collision
case 2 : [("zz",7)]
```

**Implémentation par chaînage** (plus simple à écrire que l'adressage ouvert de CPython) :

```python
class TableHachage:
    def __init__(self, capacite=8):
        self.cases = [[] for _ in range(capacite)]
        self.n = 0

    def _case(self, cle):
        return self.cases[hash(cle) % len(self.cases)]

    def put(self, cle, valeur):
        case = self._case(cle)
        for i, (c, _) in enumerate(case):
            if c == cle:
                case[i] = (cle, valeur)       # mise à jour
                return
        case.append((cle, valeur))
        self.n += 1
        if self.n / len(self.cases) > 0.7:    # facteur de charge
            self._agrandir()

    def get(self, cle):
        for c, v in self._case(cle):
            if c == cle:
                return v
        raise KeyError(cle)

    def remove(self, cle):
        case = self._case(cle)
        for i, (c, _) in enumerate(case):
            if c == cle:
                del case[i]
                self.n -= 1
                return
        raise KeyError(cle)

    def _agrandir(self):
        paires = [p for case in self.cases for p in case]
        self.cases = [[] for _ in range(2 * len(self.cases))]
        for c, v in paires:                   # rehachage
            self._case(c).append((c, v))

th = TableHachage()
for i in range(20):
    th.put(f"k{i}", i)
th.put("k3", 33)
assert th.get("k3") == 33 and th.n == 20
th.remove("k3")
assert th.n == 19
```

**Complexité** : `put`, `get`, `remove` O(1) en moyenne (amorti pour `put`), O(n) au pire ; mémoire O(n).

**Avantages** : rapidité. **Limites** : pas d'ordre de tri, pas de requêtes par intervalle. **Applications** : caches, index, `dict`, `set`.

**Comparaison.** Un arbre équilibré garantit O(log n) au pire et garde les clés triées.

**Question d'entretien.** *« Qu'est-ce que le facteur de charge ? »* Le rapport éléments / cases. S'il est trop grand, les collisions augmentent ; on agrandit alors la table.

# PARTIE 4 — Structures non linéaires

## 4.1 Arbres : définition et vocabulaire

**C'est quoi ?** Une structure hiérarchique de nœuds, avec une racine et **sans cycle**. Chaque nœud, sauf la racine, a un seul parent.

**Pourquoi ?** Représenter des hiérarchies et permettre des recherches qui éliminent de grandes parties des données.

**Analogie.** Les dossiers d'un ordinateur.

```text
                 A           <- racine (root), profondeur 0
               /   \
              B     C        <- profondeur 1
             / \     \
            D   E     F      <- profondeur 2 (D, E, F : feuilles)
```

| Terme | Sens | Dans l'exemple |
|---|---|---|
| Root | nœud sans parent | A |
| Parent / Child | lien direct | B est parent de D |
| Leaf | nœud sans enfant | D, E, F |
| Edge | lien parent-enfant | A-B |
| Depth (profondeur) | nombre d'arêtes depuis la racine | E : 2 |
| Height (hauteur) | plus long chemin vers une feuille | A : 2, B : 1 |

Un arbre de `n` nœuds (n ≥ 1) a exactement `n - 1` arêtes.

## 4.2 Binary Tree (arbre binaire)

**C'est quoi ?** Chaque nœud a **au plus deux** enfants : gauche et droit.

**Pourquoi ?** C'est la base des BST, des tas et des arbres d'expressions.

**Fonctionnement : les quatre parcours**

```text
        1
       / \          préfixe  (racine, G, D)  : 1 2 4 5 3
      2   3         infixe   (G, racine, D)  : 4 2 5 1 3
     / \            postfixe (G, D, racine)  : 4 5 2 3 1
    4   5           niveaux                  : 1 2 3 4 5
```

**Analogie.** Un jeu « oui ou non » : chaque question ouvre deux chemins.

```python
from collections import deque

class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def prefixe(n):
    return [] if n is None else [n.val] + prefixe(n.left) + prefixe(n.right)

def infixe(n):
    return [] if n is None else infixe(n.left) + [n.val] + infixe(n.right)

def postfixe(n):
    return [] if n is None else postfixe(n.left) + postfixe(n.right) + [n.val]

def niveaux(racine):
    resultat, file = [], deque([racine] if racine else [])
    while file:
        n = file.popleft()
        resultat.append(n.val)
        for enfant in (n.left, n.right):
            if enfant:
                file.append(enfant)
    return resultat

def hauteur(n):                      # arbre vide : -1
    return -1 if n is None else 1 + max(hauteur(n.left), hauteur(n.right))

r = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
assert prefixe(r) == [1, 2, 4, 5, 3]
assert infixe(r) == [4, 2, 5, 1, 3]
assert postfixe(r) == [4, 5, 2, 3, 1]
assert niveaux(r) == [1, 2, 3, 4, 5]
assert hauteur(r) == 2
```

Les trois fonctions récursives ci-dessus sont écrites pour la lisibilité : les concaténations recopient des listes (jusqu'à O(n²) sur un arbre dégénéré). Une version en O(n) ajoute les valeurs dans une seule liste partagée.

**Complexité** : un parcours bien écrit est O(n) en temps ; espace O(h) pour la récursion (h = hauteur), O(largeur) pour le parcours par niveaux.

**Quand ?** Expressions mathématiques, arbres de décision.

**Comparaison.** « Binaire » n'implique **aucun ordre** entre les valeurs, contrairement au BST.

**Question d'entretien.** *« À quoi sert chaque parcours ? »* Préfixe : copier l'arbre. Infixe : lire un BST dans l'ordre. Postfixe : supprimer ou évaluer (enfants avant parent). Niveaux : plus courte profondeur.

## 4.3 Binary Search Tree (BST)

**C'est quoi ?** Un arbre binaire ordonné : à gauche de chaque nœud, **tout** est plus petit ; à droite, **tout** est plus grand.

**Pourquoi ?** Recherche et insertion rapides en gardant les données triées.

```text
            8
          /   \
         3     10          chercher 6 : 8 -> 3 -> 6
        / \      \
       1   6      14
```

**Analogie.** Chercher un mot dans un dictionnaire papier : avant ou après ?

**Suppression, trois cas** : feuille (on l'enlève) ; un enfant (il prend sa place) ; deux enfants (on recopie le **successeur**, le plus petit à droite, puis on le supprime).

```python
def inserer(n, v):
    if n is None:
        return TreeNode(v)
    if v < n.val:
        n.left = inserer(n.left, v)
    elif v > n.val:
        n.right = inserer(n.right, v)
    return n                            # doublons ignorés

def chercher(n, v):
    while n:
        if v == n.val:
            return True
        n = n.left if v < n.val else n.right
    return False

def supprimer(n, v):
    if n is None:
        return None
    if v < n.val:
        n.left = supprimer(n.left, v)
    elif v > n.val:
        n.right = supprimer(n.right, v)
    else:
        if n.left is None:
            return n.right
        if n.right is None:
            return n.left
        s = n.right
        while s.left:
            s = s.left
        n.val = s.val
        n.right = supprimer(n.right, s.val)
    return n

bst = None
for v in [8, 3, 10, 1, 6, 14]:
    bst = inserer(bst, v)
assert infixe(bst) == [1, 3, 6, 8, 10, 14]   # trié !
assert chercher(bst, 6) and not chercher(bst, 7)
bst = supprimer(bst, 8)
assert infixe(bst) == [1, 3, 6, 10, 14]
```

**Complexité** : recherche, insertion, suppression en O(h). Équilibré : O(log n). Dégénéré (insertions triées) : O(n). Mémoire O(n).

```text
insérer 1,2,3,4 :   1
                     \
                      2       c'est devenu une liste chaînée
                       \
                        3
                         \
                          4
```

**Quand ?** Données dynamiques à garder triées, requêtes par intervalle.

**Comparaison.** Le `dict` est plus rapide en moyenne, mais ne permet pas de demander « la plus petite clé supérieure à x ».

**Question d'entretien.** *« Comment valider un BST ? »* Comparer avec les enfants directs ne suffit pas : on transmet un intervalle autorisé.

```python
def est_bst(n, mini=float("-inf"), maxi=float("inf")):
    if n is None:
        return True
    return (mini < n.val < maxi
            and est_bst(n.left, mini, n.val)
            and est_bst(n.right, n.val, maxi))

assert est_bst(bst)
piege = TreeNode(5, TreeNode(3, right=TreeNode(7)), TreeNode(8))
assert not est_bst(piege)
```

## 4.4 Balanced Tree (arbre équilibré)

**C'est quoi ?** Un arbre dont la hauteur reste en **O(log n)**.

**Pourquoi ?** Pour empêcher le pire cas du BST.

```text
Équilibré            Déséquilibré
      2                 1
     / \                 \
    1   3                 2
                           \
                            3
```

**Fonctionnement.** Après chaque modification, l'arbre se réorganise. **Analogie :** rééquilibrer les charges d'une balance au fur et à mesure.

**Exemples** : AVL (strict), arbre rouge-noir (plus souple, utilisé par `TreeMap` en Java), B-tree (bases de données, nœuds à nombreux enfants).

**En Python** : aucun arbre équilibré dans la bibliothèque standard. Pour une liste triée simple, `bisect` cherche en O(log n) mais insère en O(n).

```python
import bisect
t = [10, 30, 50]
bisect.insort(t, 40)
assert t == [10, 30, 40, 50]
assert bisect.bisect_left(t, 40) == 2
```

**Question d'entretien.** *« Pourquoi les bases de données utilisent-elles des B-trees ? »* Chaque nœud contient beaucoup de clés : l'arbre est très peu profond, donc peu de lectures disque.

## 4.5 AVL Tree

**C'est quoi ?** Un BST où, pour chaque nœud, les hauteurs gauche et droite diffèrent d'**au plus 1**.

**Pourquoi ?** Garantir O(log n) même au pire.

**Fonctionnement : les rotations.** Une rotation change la forme sans casser l'ordre.

```text
Rotation droite sur 30 :

        30                20
       /                 /  \
      20       ==>      10   30
     /
    10
```

| Déséquilibre | Correction |
|---|---|
| gauche-gauche | rotation droite |
| droite-droite | rotation gauche |
| gauche-droite | rotation gauche sur l'enfant, puis droite |
| droite-gauche | rotation droite sur l'enfant, puis gauche |

**Analogie.** Remonter l'élément du milieu pour que le mobile tienne droit.

```python
class AVLNode(TreeNode):
    def __init__(self, val):
        super().__init__(val)
        self.h = 0

def h(n):
    return n.h if n else -1

def maj(n):
    n.h = 1 + max(h(n.left), h(n.right))

def rot_droite(y):
    x = y.left
    y.left, x.right = x.right, y
    maj(y)
    maj(x)
    return x                    # nouvelle racine du sous-arbre

def rot_gauche(x):
    y = x.right
    x.right, y.left = y.left, x
    maj(x)
    maj(y)
    return y

def inserer_avl(n, v):
    if n is None:
        return AVLNode(v)
    if v < n.val:
        n.left = inserer_avl(n.left, v)
    elif v > n.val:
        n.right = inserer_avl(n.right, v)
    else:
        return n
    maj(n)
    balance = h(n.left) - h(n.right)
    if balance > 1:
        if v > n.left.val:                  # cas gauche-droite
            n.left = rot_gauche(n.left)
        return rot_droite(n)
    if balance < -1:
        if v < n.right.val:                 # cas droite-gauche
            n.right = rot_droite(n.right)
        return rot_gauche(n)
    return n

avl = None
for v in range(1, 8):
    avl = inserer_avl(avl, v)
assert avl.val == 4 and avl.h == 2
assert infixe(avl) == list(range(1, 8))
```

**Complexité** : recherche, insertion, suppression O(log n) ; une rotation est O(1) ; mémoire O(n). La suppression suit le même principe : supprimer comme dans un BST, puis rééquilibrer en remontant.

**Quand ?** Beaucoup de lectures, besoin de garanties.

**Comparaison.** AVL : plus strict, recherches un peu plus rapides. Rouge-noir : moins de rotations lors des mises à jour.

**Question d'entretien.** *« Qu'apporte un AVL par rapport à un BST ? »* La garantie d'une hauteur logarithmique, au prix d'un peu de travail à chaque mise à jour.

## 4.6 Heap (tas), Min Heap et Max Heap

**C'est quoi ?** Un arbre binaire **complet** (rempli niveau par niveau, de gauche à droite) avec une règle :

- **Min Heap** : chaque parent ≤ ses enfants (la racine est le minimum).
- **Max Heap** : chaque parent ≥ ses enfants (la racine est le maximum).

**Pourquoi ?** Obtenir l'extrême en O(1) sans trier tout le reste.

```text
Min heap :        1                Max heap :        9
                /   \                              /   \
               3     2                            7     8
              / \   /                            / \
             7   4 5                            3   4

Tableau du min heap : [1, 3, 2, 7, 4, 5]
parent(i) = (i-1)//2    gauche = 2i+1    droite = 2i+2
```

**Analogie.** Un organigramme où le plus urgent monte toujours au sommet.

**Fonctionnement.** Insertion : on ajoute à la fin, puis on **remonte**. Retrait : on met le dernier à la racine, puis on **descend**.

```python
class MinHeap:
    def __init__(self):
        self.t = []

    def push(self, x):
        self.t.append(x)
        i = len(self.t) - 1
        while i > 0:
            p = (i - 1) // 2
            if self.t[p] <= self.t[i]:
                break
            self.t[p], self.t[i] = self.t[i], self.t[p]
            i = p

    def pop(self):
        if not self.t:
            raise IndexError("tas vide")
        racine, dernier = self.t[0], self.t.pop()
        if self.t:
            self.t[0] = dernier
            i, n = 0, len(self.t)
            while True:
                m = i
                for c in (2 * i + 1, 2 * i + 2):
                    if c < n and self.t[c] < self.t[m]:
                        m = c               # le plus petit des trois
                if m == i:
                    break
                self.t[i], self.t[m] = self.t[m], self.t[i]
                i = m
        return racine

tas = MinHeap()
for v in [5, 3, 7, 1]:
    tas.push(v)
assert [tas.pop() for _ in range(4)] == [1, 3, 5, 7]
```

Avec `heapq` :

```python
import heapq

t = [5, 3, 7, 1]
heapq.heapify(t)                       # O(n)
assert t[0] == 1
heapq.heappush(t, 0)
assert heapq.heappop(t) == 0

# Max heap : on stocke les opposés
maxi = [-v for v in [5, 3, 7]]
heapq.heapify(maxi)
assert -heapq.heappop(maxi) == 7

assert heapq.nlargest(2, [4, 9, 1, 6]) == [9, 6]
```

Depuis Python 3.14, `heapq` propose aussi `heapify_max`, `heappush_max` et `heappop_max`. La négation reste utile pour les versions antérieures.

**Complexité** : voir l'extrême O(1) ; `push`, `pop` O(log n) ; `heapify` O(n) ; recherche O(n). Mémoire O(n).

**Quand ?** Priorités, top-k, fusion de listes triées, médiane en flux.

**Comparaison.** Un tas n'est **pas trié** : seul l'ordre parent-enfant est garanti.

**Question d'entretien.** *« Pourquoi `heapify` est-il en O(n) ? »* On descend les nœuds en partant du bas. La plupart sont près des feuilles et descendent très peu ; la somme des descentes reste proportionnelle à n.

## 4.7 Trie (arbre préfixe)

**C'est quoi ?** Un arbre où chaque arête porte un caractère ; un chemin depuis la racine forme un préfixe.

**Pourquoi ?** Trouver rapidement tous les mots commençant par « pro ».

```text
         (racine)
            |
            c
            |
            a
          /   \
         r*    s*         mots : car, cas, carte
         |                * = fin d'un mot
         t
         |
         e*
```

**Analogie.** La saisie automatique du téléphone.

```python
class TrieNode:
    def __init__(self):
        self.enfants = {}
        self.fin = False

class Trie:
    def __init__(self):
        self.racine = TrieNode()

    def inserer(self, mot):
        n = self.racine
        for c in mot:
            n = n.enfants.setdefault(c, TrieNode())
        n.fin = True

    def _noeud(self, prefixe):
        n = self.racine
        for c in prefixe:
            n = n.enfants.get(c)
            if n is None:
                return None
        return n

    def contient(self, mot):
        n = self._noeud(mot)
        return n is not None and n.fin

    def completer(self, prefixe):
        depart = self._noeud(prefixe)
        mots = []
        def explorer(n, courant):
            if n.fin:
                mots.append(courant)
            for c, e in n.enfants.items():
                explorer(e, courant + c)
        if depart:
            explorer(depart, prefixe)
        return mots

trie = Trie()
for m in ["car", "cas", "carte"]:
    trie.inserer(m)
assert trie.contient("car") and not trie.contient("ca")
assert sorted(trie.completer("car")) == ["car", "carte"]
```

**Complexité** : insertion et recherche O(L), L = longueur du mot ; atteindre un préfixe O(P), puis explorer le sous-arbre. Mémoire : jusqu'au nombre total de caractères insérés.

**Quand ?** Autocomplétion, correcteur, routage IP. **Limite :** gourmand en mémoire.

**Comparaison.** Un `set` teste un mot entier en O(L), mais doit tout parcourir pour un préfixe.

**Question d'entretien.** *« Pourquoi un booléen `fin` ? »* Pour distinguer un mot inséré (`car`) d'un simple préfixe (`ca`).

## 4.8 Graphs (graphes)

**C'est quoi ?** Des **sommets** (vertices, V) reliés par des **arêtes** (edges, E). Un arbre est un graphe particulier : connexe et sans cycle.

**Pourquoi ?** Modéliser des relations quelconques : routes, amitiés, dépendances.

```text
Non orienté          Orienté             Pondéré

 A --- B             A ---> B            A --5-- B
 |     |             ^      |            |       |
 C --- D             |      v            2       1
                     C <--- D            C --8-- D
```

- **Orienté** : l'arête a un sens (suivre quelqu'un). **Non orienté** : relation réciproque.
- **Pondéré** : chaque arête a un coût (distance). **Non pondéré** : tous égaux.

**Analogie.** Un plan de métro.

**Les deux représentations** (graphe non orienté ci-dessus, A=0, B=1, C=2, D=3)

```text
Liste d'adjacence        Matrice d'adjacence
A : B, C                     A B C D
B : A, D                  A  0 1 1 0
C : A, D                  B  1 0 0 1
D : B, C                  C  1 0 0 1
                          D  0 1 1 0
```

```python
from collections import defaultdict

def liste_adjacence(aretes, oriente=False):
    g = defaultdict(list)
    for u, v in aretes:
        g[u].append(v)
        if oriente:
            g[v]                  # crée le sommet v s'il n'existe pas
        else:
            g[v].append(u)
    return dict(g)

def matrice_adjacence(n, aretes, oriente=False):
    m = [[0] * n for _ in range(n)]
    for u, v in aretes:
        m[u][v] = 1
        if not oriente:
            m[v][u] = 1
    return m

g = liste_adjacence([("A", "B"), ("A", "C"), ("B", "D"), ("C", "D")])
assert g["A"] == ["B", "C"]
m = matrice_adjacence(4, [(0, 1), (0, 2), (1, 3), (2, 3)])
assert m[0] == [0, 1, 1, 0]

pondere = {"A": [("B", 5), ("C", 2)], "B": [("D", 1)],
           "C": [("D", 8)], "D": []}
```

| | Liste d'adjacence | Matrice |
|---|---|---|
| Mémoire | O(V + E) | O(V²) |
| Arête u-v ? | O(degré de u) | O(1) |
| Voisins de u | O(degré de u) | O(V) |
| Idéale pour | graphe peu dense | graphe dense |

**Question d'entretien.** *« Laquelle choisir ? »* La liste dans la plupart des cas, car les graphes réels sont peu denses.

## 4.9 BFS (parcours en largeur)

**C'est quoi ?** Explorer d'abord les voisins, puis les voisins des voisins.

**Pourquoi ?** Il trouve le plus court chemin **en nombre d'arêtes** dans un graphe non pondéré.

```text
        A            niveau 0 : A
       / \           niveau 1 : B C
      B   C          niveau 2 : D E
      |   |
      D   E
```

**Analogie.** Les ondes d'un caillou dans l'eau.

**Fonctionnement.** Une **file** et un ensemble des sommets déjà découverts. On marque au moment d'**enfiler**, pour éviter les doublons.

```python
from collections import deque

def bfs(g, depart):
    vus, ordre, file = {depart}, [], deque([depart])
    while file:
        u = file.popleft()
        ordre.append(u)
        for v in g[u]:
            if v not in vus:
                vus.add(v)
                file.append(v)
    return ordre

def plus_court_chemin(g, depart, but):
    parent, file = {depart: None}, deque([depart])
    while file:
        u = file.popleft()
        if u == but:
            chemin = []
            while u is not None:
                chemin.append(u)
                u = parent[u]
            return chemin[::-1]
        for v in g[u]:
            if v not in parent:
                parent[v] = u
                file.append(v)
    return None

assert bfs(g, "A") == ["A", "B", "C", "D"]
assert plus_court_chemin(g, "A", "D") == ["A", "B", "D"]
```

**Complexité** : temps O(V + E) avec liste d'adjacence (O(V²) avec matrice) ; espace O(V).

**Quand ?** Distances minimales, degrés de séparation, sortie de labyrinthe.

**Question d'entretien.** *« Pourquoi BFS donne-t-il le plus court chemin ? »* Il visite les sommets par distance croissante : la première arrivée utilise le moins d'arêtes.

## 4.10 DFS (parcours en profondeur)

**C'est quoi ?** Aller le plus loin possible, puis revenir en arrière.

**Pourquoi ?** Explorer des chemins complets : cycles, composantes, ordre des dépendances.

```text
        A
       / \        ordre possible : A B D C E
      B   C
      |   |
      D   E
```

**Analogie.** Explorer un labyrinthe en suivant un couloir jusqu'au bout.

**Fonctionnement.** Une **pile** : explicite ou pile d'appels (récursion).

```python
def dfs_recursif(g, u, vus=None, ordre=None):
    if vus is None:
        vus, ordre = set(), []
    vus.add(u)
    ordre.append(u)
    for v in g[u]:
        if v not in vus:
            dfs_recursif(g, v, vus, ordre)
    return ordre

def dfs_iteratif(g, depart):
    vus, ordre, pile = set(), [], [depart]
    while pile:
        u = pile.pop()
        if u not in vus:
            vus.add(u)
            ordre.append(u)
            pile.extend(reversed(g[u]))
    return ordre

assert dfs_recursif(g, "A") == ["A", "B", "D", "C"]
assert dfs_iteratif(g, "A") == ["A", "B", "D", "C"]
```

**Complexité** : temps O(V + E), espace O(V) pour cette version récursive. La version itérative ci-dessus peut empiler un sommet plusieurs fois : espace O(V + E).

**Quand ?** Détection de cycles, tri topologique, retour sur trace (sudoku).

**Comparaison.** BFS : file, niveau par niveau. DFS : pile, branche par branche.

**Question d'entretien.** *« Quel risque avec DFS récursif en Python ? »* La limite de récursion (environ 1000 par défaut) : sur un grand graphe, utiliser la version itérative.

## 4.11 Plus courts chemins pondérés et tri topologique

**Dijkstra** : plus court chemin avec des poids **positifs ou nuls**. On traite toujours le sommet le plus proche connu (file de priorité).

```python
import heapq

def dijkstra(g, source):
    dist = {s: float("inf") for s in g}
    dist[source] = 0
    tas = [(0, source)]
    while tas:
        d, u = heapq.heappop(tas)
        if d > dist[u]:
            continue                  # entrée périmée
        for v, poids in g[u]:
            if d + poids < dist[v]:
                dist[v] = d + poids
                heapq.heappush(tas, (dist[v], v))
    return dist

assert dijkstra(pondere, "A") == {"A": 0, "B": 5, "C": 2, "D": 6}
```

Complexité : O((V + E) log V) pour un graphe simple ; espace O(V + E). Avec des poids négatifs, on utilise Bellman-Ford.

**Tri topologique** : ordonner les tâches d'un graphe orienté **sans cycle** pour que chaque prérequis passe avant (algorithme de Kahn).

```python
def tri_topologique(g):
    degre = {u: 0 for u in g}             # arêtes entrantes
    for u in g:
        for v in g[u]:
            degre[v] += 1
    file = deque(u for u in g if degre[u] == 0)
    ordre = []
    while file:
        u = file.popleft()
        ordre.append(u)
        for v in g[u]:
            degre[v] -= 1
            if degre[v] == 0:
                file.append(v)
    if len(ordre) != len(g):
        raise ValueError("cycle détecté")
    return ordre

cours = {"python": ["algo"], "algo": ["ia"], "maths": ["ia"], "ia": []}
assert tri_topologique(cours) == ["python", "maths", "algo", "ia"]
```

Complexité : O(V + E), espace O(V).

**Applications des graphes** : GPS, réseaux sociaux, gestionnaires de paquets, routage, recommandations.

# PARTIE 5 — Structures avancées

## 5.1 Union-Find (Disjoint Set)

**C'est quoi ?** Une structure qui gère des **groupes disjoints** avec deux opérations : `find` (quel est le chef de mon groupe ?) et `union` (fusionner deux groupes).

**Pourquoi ?** Répondre vite à « ces deux éléments sont-ils connectés ? » quand les connexions arrivent une à une.

**Fonctionnement.** Chaque groupe est un arbre ; la racine est le représentant.

```text
parent = [0, 0, 0, 3, 3]

     0         3
    / \        |       deux groupes : {0,1,2} et {3,4}
   1   2       4
```

Deux optimisations : **compression de chemin** (on rapproche les nœuds de la racine) et **union par taille** (le petit arbre passe sous le grand).

**Analogie.** Des entreprises qui fusionnent : pour savoir si deux employés sont collègues, on compare leurs PDG.

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.taille = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # compression
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False               # déjà connectés
        if self.taille[ra] < self.taille[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.taille[ra] += self.taille[rb]
        return True

uf = UnionFind(5)
uf.union(0, 1)
uf.union(1, 2)
uf.union(3, 4)
assert uf.find(0) == uf.find(2)
assert uf.find(0) != uf.find(3)
```

**Complexité** : avec les deux optimisations, O(α(n)) amorti par opération, α étant la fonction inverse d'Ackermann, inférieure à 5 en pratique. Mémoire O(n).

**Quand ?** Composantes connexes, cycle dans un graphe non orienté, algorithme de Kruskal.

**Comparaison.** BFS/DFS conviennent à un graphe figé ; Union-Find à des arêtes ajoutées au fil du temps. Il ne gère pas facilement les suppressions.

**Question d'entretien.** *« Comment détecter qu'une arête crée un cycle ? »* Si ses deux extrémités ont déjà la même racine.

## 5.2 Segment Tree (arbre de segments)

**C'est quoi ?** Un arbre où chaque nœud résume un intervalle (somme, minimum, maximum).

**Pourquoi ?** Faire beaucoup de requêtes sur des intervalles **et** de modifications. Une liste simple coûte O(n) par somme ; des sommes préfixes coûtent O(n) par modification.

```text
valeurs : [2, 1, 5, 3]

              11 [0..3]
            /           \
       3 [0..1]        8 [2..3]
       /     \          /     \
      2       1        5       3
```

**Analogie.** Des totaux par jour, par semaine et par mois : on additionne les gros blocs plutôt que chaque vente.

**Fonctionnement.** Version itérative dans un tableau : les feuilles sont aux indices `n` à `2n-1`, le parent de `i` est `i // 2`.

```python
class SegmentTree:
    def __init__(self, valeurs):
        self.n = len(valeurs)
        self.t = [0] * self.n + list(valeurs)
        for i in range(self.n - 1, 0, -1):
            self.t[i] = self.t[2 * i] + self.t[2 * i + 1]

    def modifier(self, i, v):
        i += self.n
        self.t[i] = v
        while i > 1:
            i //= 2
            self.t[i] = self.t[2 * i] + self.t[2 * i + 1]

    def somme(self, gauche, droite):       # intervalle [gauche, droite[
        total = 0
        gauche += self.n
        droite += self.n
        while gauche < droite:
            if gauche % 2:                 # nœud isolé à gauche
                total += self.t[gauche]
                gauche += 1
            if droite % 2:                 # nœud isolé à droite
                droite -= 1
                total += self.t[droite]
            gauche //= 2
            droite //= 2
        return total

st = SegmentTree([2, 1, 5, 3])
assert st.somme(0, 4) == 11
assert st.somme(1, 3) == 6
st.modifier(1, 10)
assert st.somme(1, 3) == 15
```

**Complexité** : construction O(n), requête et modification O(log n), mémoire O(n).

**Quand ?** Statistiques sur des intervalles changeants. **Limite :** plus complexe qu'un tableau.

**Comparaison.** Plus général que Fenwick (minimum, maximum), mais plus volumineux.

**Question d'entretien.** *« Et si les données ne changent jamais ? »* Des sommes préfixes suffisent : O(1) par requête.

```python
from itertools import accumulate
prefixes = list(accumulate([2, 1, 5, 3], initial=0))
assert prefixes == [0, 2, 3, 8, 11]
assert prefixes[3] - prefixes[1] == 6
```

## 5.3 Fenwick Tree (Binary Indexed Tree)

**C'est quoi ?** Un tableau astucieux pour les **sommes préfixes modifiables**.

**Pourquoi ?** Même besoin que le Segment Tree pour les sommes, avec beaucoup moins de code.

**Fonctionnement.** La case `i` (à partir de 1) résume un bloc dont la longueur est le **plus petit bit à 1** de `i`, obtenu par `i & -i`.

```text
indice        1     2      3     4      5     6
binaire      001   010    011   100    101   110
couvre       [1]  [1..2]  [3]  [1..4]  [5]  [5..6]

préfixe(6) = case 6 + case 4
```

**Analogie.** Rendre une somme avec quelques gros billets plutôt que pièce par pièce.

```python
class Fenwick:
    def __init__(self, n):
        self.t = [0] * (n + 1)

    def ajouter(self, i, delta):       # i commence à 1
        while i < len(self.t):
            self.t[i] += delta
            i += i & -i                # bloc supérieur

    def prefixe(self, i):
        s = 0
        while i > 0:
            s += self.t[i]
            i -= i & -i                # bloc précédent
        return s

    def somme(self, a, b):             # bornes incluses
        return self.prefixe(b) - self.prefixe(a - 1)

fw = Fenwick(4)
for i, v in enumerate([2, 1, 5, 3], start=1):
    fw.ajouter(i, v)
assert fw.prefixe(4) == 11
assert fw.somme(2, 3) == 6
```

**Complexité** : `ajouter` et `prefixe` O(log n) ; mémoire O(n) ; construction ci-dessus O(n log n).

**Quand ?** Classements, comptage d'inversions, cumuls en direct. **Limite :** adapté surtout aux opérations inversibles comme la somme.

**Question d'entretien.** *« Fenwick ou Segment Tree ? »* Fenwick pour des sommes, car plus compact ; Segment Tree pour un minimum ou des requêtes plus complexes.

## 5.4 Monotonic Stack (pile monotone)

**C'est quoi ?** Une pile dont les éléments restent toujours croissants (ou décroissants).

**Pourquoi ?** Trouver pour chaque élément « le prochain plus grand » en O(n) au lieu de O(n²).

```text
valeurs [2, 1, 3]
lire 2 : pile [2]
lire 1 : pile [2, 1]
lire 3 : 3 > 1 -> dépiler 1 ; 3 > 2 -> dépiler 2 ; pile [3]
```

**Analogie.** Des personnes en file regardant devant : une grande personne cache définitivement les petites.

**Fonctionnement.** La pile garde les indices « en attente d'une réponse ».

```python
def prochain_plus_grand(t):
    reponse = [-1] * len(t)
    pile = []                           # indices, valeurs décroissantes
    for i, v in enumerate(t):
        while pile and t[pile[-1]] < v:
            reponse[pile.pop()] = v     # v répond à cette attente
        pile.append(i)
    return reponse

assert prochain_plus_grand([2, 1, 3, 1]) == [3, 3, -1, -1]
```

**Complexité** : O(n) temps (chaque indice est empilé et dépilé au plus une fois), O(n) espace.

**Quand ?** Températures plus chaudes à venir, plus grand rectangle d'un histogramme, cours boursiers.

**Comparaison.** Une pile ordinaire n'impose aucun ordre.

**Question d'entretien.** *« Pourquoi est-ce O(n) malgré le `while` dans le `for` ? »* Il y a au total au plus n dépilements sur toute l'exécution.

## 5.5 Monotonic Queue (file monotone)

**C'est quoi ?** Une deque dont les valeurs restent décroissantes (pour un maximum).

**Pourquoi ?** Obtenir le maximum d'une **fenêtre glissante** en O(n) total.

```text
t = [1, 3, -1, 2], fenêtre 3
[1  3 -1] 2  -> 3
 1 [3 -1  2] -> 3
```

**Analogie.** Un candidat plus jeune et plus fort élimine les anciens plus faibles : ils ne seront jamais choisis.

```python
from collections import deque

def max_fenetre(t, k):
    d, res = deque(), []                 # d contient des indices
    for i, v in enumerate(t):
        while d and t[d[-1]] <= v:       # les plus faibles sortent
            d.pop()
        d.append(i)
        if d[0] <= i - k:                # sorti de la fenêtre
            d.popleft()
        if i >= k - 1:
            res.append(t[d[0]])
    return res

assert max_fenetre([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
```

**Complexité** : O(n) temps, O(k) mémoire auxiliaire (hors résultat).

**Quand ?** Pics de trafic sur les k dernières minutes.

**Comparaison.** Un tas donne aussi le maximum, mais en O(n log n).

**Question d'entretien.** *« Pourquoi stocker les indices ? »* Pour savoir quand un élément sort de la fenêtre.

## 5.6 LRU Cache

**C'est quoi ?** Un cache de taille limitée qui supprime l'élément **utilisé le moins récemment** (*Least Recently Used*).

**Pourquoi ?** La mémoire est limitée, et ce qui a servi récemment resservira probablement.

**Fonctionnement.** Dictionnaire (trouver en O(1)) + liste doublement chaînée (réordonner en O(1)).

```text
dict : clé -> nœud
liste : [ancien] <-> ... <-> [récent]
```

**Analogie.** Un petit bureau : on range les dossiers qu'on n'a pas touchés depuis longtemps.

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacite):
        self.cap = capacite
        self.d = OrderedDict()

    def get(self, cle):
        if cle not in self.d:
            return -1
        self.d.move_to_end(cle)           # devient le plus récent
        return self.d[cle]

    def put(self, cle, valeur):
        if cle in self.d:
            self.d.move_to_end(cle)
        self.d[cle] = valeur
        if len(self.d) > self.cap:
            self.d.popitem(last=False)    # retire le plus ancien

c = LRUCache(2)
c.put("a", 1)
c.put("b", 2)
assert c.get("a") == 1
c.put("c", 3)                             # évince b
assert c.get("b") == -1 and c.get("c") == 3
```

En pratique, pour mettre en cache une fonction :

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

assert fib(80) == 23416728348467685     # sans cache : temps exponentiel
```

**Complexité** : `get` et `put` O(1) en moyenne ; mémoire O(capacité).

**Quand ?** Pages web, résultats de requêtes. **Limite :** un grand parcours séquentiel peut vider le cache utile.

**Comparaison.** LFU évince le **moins souvent** utilisé ; FIFO le plus ancien arrivé.

**Question d'entretien.** *« Implémentez-le sans `OrderedDict`. »* Associez un `dict` à la liste double de la section 3.4 : `get` déplace le nœud en fin, et `put` retire le nœud du début quand la capacité est dépassée. Stockez la clé dans le nœud pour pouvoir la supprimer du dictionnaire.

## 5.7 Bloom Filter

**C'est quoi ?** Une structure très compacte qui répond : « **certainement absent** » ou « **peut-être présent** ».

**Pourquoi ?** Tester l'appartenance à un immense ensemble sans le stocker, et éviter des accès disque inutiles.

**Fonctionnement.** Un tableau de bits et k fonctions de hachage.

```text
bits :     0 1 0 0 1 0 0 1 0 0
ajout(x) :   ^     ^     ^      on met k bits à 1
test(y)  : si un seul de ses k bits vaut 0, y est absent
```

**Analogie.** Un videur physionomiste : « jamais vu » est sûr, « sa tête me dit quelque chose » doit être vérifié.

```python
import hashlib

class BloomFilter:
    def __init__(self, m=1000, k=3):
        self.m, self.k = m, k
        self.bits = bytearray(m)          # 1 octet par case, pour simplifier

    def _positions(self, x):
        for i in range(self.k):
            h = hashlib.sha256(f"{i}:{x}".encode()).digest()
            yield int.from_bytes(h[:8], "big") % self.m

    def add(self, x):
        for p in self._positions(x):
            self.bits[p] = 1

    def might_contain(self, x):
        return all(self.bits[p] for p in self._positions(x))

bf = BloomFilter()
bf.add("alice")
assert bf.might_contain("alice")          # jamais de faux négatif
```

**Complexité** : ajout et test O(k) (plus le coût du hachage) ; mémoire O(m) bits (un vrai filtre compacte les bits).

**Avantages** : mémoire minuscule. **Limites** : faux positifs, pas de suppression dans la version classique. Probabilité approximative de faux positif après n ajouts : (1 - e^(-kn/m))^k.

**Comparaison.** Un `set` est exact, mais beaucoup plus gros.

**Question d'entretien.** *« Peut-il y avoir des faux négatifs ? »* Non, tant qu'on ne remet jamais de bit à 0.

# PARTIE 6 — Comparaisons et complexités

## 6.1 List, Tuple, Set, Dictionary

| Critère | `list` | `tuple` | `set` | `dict` |
|---|---|---|---|---|
| Mutable | oui | non | oui | oui |
| Ordre | positions | positions | non garanti | insertion |
| Doublons | oui | oui | non | clés uniques |
| Accès | indice | indice | aucun | clé |
| `x in` | O(n) | O(n) | O(1) moyen | O(1) moyen (clés) |
| Hashable | non | selon contenu | non | non |
| Usage | suite évolutive | enregistrement | unicité | association |

## 6.2 Stack, Queue, Deque

| Critère | Stack | Queue | Deque |
|---|---|---|---|
| Règle | LIFO | FIFO | deux extrémités |
| Ajout | sommet | arrière | avant ou arrière |
| Retrait | sommet | avant | avant ou arrière |
| Python | `list` | `deque` | `deque` |
| Coût | O(1) amorti | O(1) | O(1) aux bouts |
| Usage | DFS, annulation | BFS, tâches | fenêtre glissante |

## 6.3 Array et Linked List

| Critère | Array | Linked List |
|---|---|---|
| Mémoire | contiguë | dispersée, plus des liens |
| Accès au k-ième | O(1) | O(k) |
| Insertion au début | O(n) | O(1) |
| Insertion à la fin | O(1) amorti (dynamique) | O(1) avec `tail` |
| Insertion à un nœud connu | O(n) (décalage) | O(1) après le nœud |
| Cache processeur | favorable | défavorable |

## 6.4 Min Heap et Max Heap

| Critère | Min Heap | Max Heap |
|---|---|---|
| Règle | parent ≤ enfants | parent ≥ enfants |
| Racine | minimum | maximum |
| Python | `heapq` | opposés, ou fonctions `_max` (3.14+) |
| Usage typique | k plus grands (taille k), Dijkstra | k plus petits (taille k) |
| `push` / `pop` / voir | O(log n) / O(log n) / O(1) | identique |

## 6.5 BFS et DFS

| Critère | BFS | DFS |
|---|---|---|
| Structure | file | pile ou récursion |
| Ordre | par niveaux | par branches |
| Temps (liste d'adj.) | O(V + E) | O(V + E) |
| Espace | O(V), grand si graphe large | O(V), grand si graphe profond |
| Plus court chemin | oui (non pondéré) | non garanti |
| Usage | distances | cycles, tri topologique |

## 6.6 Binary Search Tree et Heap

| Critère | BST | Heap |
|---|---|---|
| Ordre | gauche < nœud < droite | parent / enfants seulement |
| Forme | quelconque | complet |
| Recherche | O(h) | O(n) |
| Minimum | O(h) | O(1) (min heap) |
| Insertion | O(h) | O(log n) |
| Parcours trié | infixe en O(n) | pops successifs en O(n log n) |

h vaut O(log n) si l'arbre est équilibré, O(n) sinon.

## 6.7 Tableau général de complexité

Légende : `*` = en moyenne ; `a` = amorti.

| Structure | Access | Search | Insertion | Deletion | Append | Pop | Lookup |
|---|---|---|---|---|---|---|---|
| `list` | O(1) | O(n) | O(n) | O(n) | O(1) a | fin O(1) a | indice O(1) |
| `tuple` | O(1) | O(n) | impossible | impossible | - | - | indice O(1) |
| `str` | O(1) | O(n·m) pire | impossible | impossible | - | - | indice O(1) |
| `dict` | clé O(1)* | clé O(1)* | O(1)* a | O(1)* | - | `pop(k)` O(1)* | O(1)* |
| `set` | - | O(1)* | O(1)* a | O(1)* | - | O(1)* a | O(1)* |
| `deque` | milieu O(n) | O(n) | bouts O(1) | bouts O(1) | O(1) | O(1) | indice O(n) |
| Liste chaînée simple | O(n) | O(n) | tête O(1) | tête O(1) | O(1) avec tail | tête O(1), fin O(n) | O(n) |
| Liste chaînée double | O(n) | O(n) | nœud connu O(1) | nœud connu O(1) | O(1) | O(1) | O(n) |
| Pile | sommet O(1) | O(n) | O(1) a | O(1) | - | O(1) | sommet O(1) |
| File | avant O(1) | O(n) | O(1) | O(1) | O(1) | O(1) | avant O(1) |
| Heap | racine O(1) | O(n) | O(log n) | racine O(log n) | - | O(log n) | racine O(1) |
| BST | O(h) | O(h) | O(h) | O(h) | - | - | O(h) |
| AVL | O(log n) | O(log n) | O(log n) | O(log n) | - | - | O(log n) |
| Trie (mot de longueur L) | - | O(L) | O(L) | O(L) | - | - | O(L) |

Précisions :

- Les lignes marquées `*` peuvent atteindre O(n) au pire (collisions).
- Supprimer un élément quelconque d'un tas dont on connaît l'indice est O(log n), mais trouver cet indice coûte O(n), sauf si on le mémorise à part.
- Une liste chaînée ne supprime en O(1) que si l'on possède déjà la bonne référence (le précédent, pour une liste simple).

## 6.8 Comment choisir ?

```text
Accès par position ? .................. list
Association clé -> valeur ? ........... dict
Présence ou unicité ? ................. set
Dernier arrivé, premier servi ? ....... list (pile)
Premier arrivé, premier servi ? ....... deque
Toujours le plus petit / grand ? ...... heapq
Recherche par préfixe ? ............... Trie
Relations entre objets ? .............. graphe
Fusion de groupes ? ................... Union-Find
Sommes d'intervalles modifiables ? .... Fenwick / Segment Tree
```

# PARTIE 7 — Exercices pratiques

Essayez chaque exercice avant de lire la correction.

## Niveau 1 — Fondamentaux

### Exercice 1 : inverser une liste

**Énoncé.** Inverser une liste sur place, sans `reverse()` ni `[::-1]`.
**Exemple.** `[1, 2, 3, 4]` donne `[4, 3, 2, 1]`.
*Indice : deux pointeurs.*

```python
def inverser(t):
    i, j = 0, len(t) - 1
    while i < j:
        t[i], t[j] = t[j], t[i]
        i += 1
        j -= 1
    return t

assert inverser([1, 2, 3, 4]) == [4, 3, 2, 1]
assert inverser([]) == []
```

**Raisonnement.** On échange les extrémités puis on se rapproche du centre. **Complexité :** temps O(n), espace O(1).

### Exercice 2 : détecter les doublons

**Énoncé.** Renvoyer les valeurs apparaissant au moins deux fois, dans l'ordre où le doublon est découvert.
**Exemple.** `[1, 3, 1, 2, 3, 1]` donne `[1, 3]`.
*Indice : deux ensembles.*

```python
def doublons(t):
    vus, deja, res = set(), set(), []
    for v in t:
        if v in vus and v not in deja:
            res.append(v)
            deja.add(v)
        vus.add(v)
    return res

assert doublons([1, 3, 1, 2, 3, 1]) == [1, 3]
```

**Raisonnement.** `vus` mémorise le passé ; `deja` empêche de signaler deux fois. **Complexité :** temps O(n) moyen, espace O(n).

### Exercice 3 : recherche dichotomique de la première occurrence

**Énoncé.** Dans une liste triée, renvoyer le premier indice de `x`, ou -1.
**Exemple.** `[1, 2, 2, 2, 5]`, `x = 2` donne `1`.
*Indice : ne pas s'arrêter à la première égalité.*

```python
def premiere_position(t, x):
    g, d = 0, len(t)
    while g < d:
        m = (g + d) // 2
        if t[m] < x:
            g = m + 1
        else:
            d = m
    return g if g < len(t) and t[g] == x else -1

assert premiere_position([1, 2, 2, 2, 5], 2) == 1
assert premiere_position([1, 2], 3) == -1
```

**Raisonnement.** On cherche la première case dont la valeur est ≥ `x`. **Complexité :** O(log n) temps, O(1) espace.

## Niveau 2 — Structures natives

### Exercice 4 : éléments les plus fréquents

**Énoncé.** Renvoyer les `k` éléments les plus fréquents.
**Exemple.** `[1,1,1,2,2,3]`, `k = 2` donne `[1, 2]`.
*Indice : compter d'abord.*

```python
import heapq
from collections import Counter

def top_k(t, k):
    c = Counter(t)
    return heapq.nlargest(k, c, key=c.get)

assert top_k([1, 1, 1, 2, 2, 3], 2) == [1, 2]
```

**Raisonnement.** `Counter` compte, puis un tas de taille `k` garde les meilleurs sans tout trier. **Complexité :** O(n + u log k), u = nombre de valeurs distinctes ; espace O(u + k).

### Exercice 5 : premier caractère non répétitif

**Énoncé.** Renvoyer le premier caractère qui n'apparaît qu'une fois, ou `None`.
**Exemple.** `"swiss"` donne `"w"`.
*Indice : deux passages.*

```python
def premier_unique(s):
    c = Counter(s)
    return next((ch for ch in s if c[ch] == 1), None)

assert premier_unique("swiss") == "w"
assert premier_unique("aabb") is None
```

**Raisonnement.** Le premier passage compte, le second respecte l'ordre. `next(..., None)` prend le premier résultat ou `None`. **Complexité :** O(n) temps, O(u) espace.

### Exercice 6 : deux nombres de somme donnée

**Énoncé.** Renvoyer les indices de deux éléments dont la somme vaut `cible`.
**Exemple.** `[2, 7, 11, 15]`, `9` donne `(0, 1)`.
*Indice : de quoi ai-je besoin pour compléter la valeur courante ?*

```python
def two_sum(t, cible):
    index = {}                     # valeur -> indice
    for i, v in enumerate(t):
        if cible - v in index:
            return index[cible - v], i
        index[v] = i
    return None

assert two_sum([2, 7, 11, 15], 9) == (0, 1)
assert two_sum([3, 3], 6) == (0, 1)
```

**Raisonnement.** On cherche le complément avant d'ajouter la valeur courante, ce qui évite de l'utiliser deux fois. **Complexité :** O(n) moyen, espace O(n).

### Exercice 7 : grouper les anagrammes

**Énoncé.** Regrouper les mots formés des mêmes lettres.
**Exemple.** `["rame", "mare", "bol", "lob"]` donne `[["rame","mare"], ["bol","lob"]]`.
*Indice : quelle clé est commune à deux anagrammes ?*

```python
from collections import defaultdict

def grouper(mots):
    g = defaultdict(list)
    for m in mots:
        g["".join(sorted(m))].append(m)
    return list(g.values())

assert grouper(["rame", "mare", "bol", "lob"]) == [["rame", "mare"],
                                                   ["bol", "lob"]]
```

**Raisonnement.** Les lettres triées forment une signature. **Complexité :** O(n · L log L) temps, O(n · L) espace.

## Niveau 3 — Piles, files, listes chaînées

### Exercice 8 : parenthèses équilibrées

**Énoncé.** Vérifier que `()[]{}` sont correctement imbriqués.
**Exemple.** `"{[()]}"` donne `True` ; `"([)]"` donne `False`.
*Indice : la dernière ouverte doit être la première fermée.*

```python
def equilibre(s):
    paires = {")": "(", "]": "[", "}": "{"}
    pile = []
    for c in s:
        if c in "([{":
            pile.append(c)
        elif c in paires:
            if not pile or pile.pop() != paires[c]:
                return False
    return not pile

assert equilibre("{[()]}")
assert not equilibre("([)]")
assert not equilibre("((")
```

**Raisonnement.** C'est un comportement LIFO. À la fin, la pile doit être vide. **Complexité :** O(n) temps et espace.

### Exercice 9 : implémenter une Stack avec minimum en O(1)

**Énoncé.** Pile offrant `push`, `pop` et `minimum` en O(1).
**Exemple.** push 5, 2, 8 : minimum 2 ; après deux `pop` : 5.
*Indice : mémoriser le minimum à chaque niveau.* (La pile simple est en section 3.6.)

```python
class MinStack:
    def __init__(self):
        self.t = []                         # (valeur, min jusqu'ici)

    def push(self, x):
        m = min(x, self.t[-1][1]) if self.t else x
        self.t.append((x, m))

    def pop(self):
        return self.t.pop()[0]

    def minimum(self):
        return self.t[-1][1]

s = MinStack()
for v in (5, 2, 8):
    s.push(v)
assert s.minimum() == 2
s.pop()
s.pop()
assert s.minimum() == 5
```

**Raisonnement.** Chaque étage se souvient de son minimum : dépiler restaure l'ancien. **Complexité :** O(1) par opération (amorti pour `push`), espace O(n).

### Exercice 10 : implémenter une Queue avec une liste chaînée

**Énoncé.** File en O(1) sans `deque`.
**Exemple.** enqueue 1, 2 ; dequeue renvoie 1.
*Indice : garder la tête et la queue.*

```python
class Node:
    def __init__(self, v, nxt=None):
        self.v, self.nxt = v, nxt

class LinkedQueue:
    def __init__(self):
        self.head = self.tail = None

    def enqueue(self, v):
        n = Node(v)
        if self.tail:
            self.tail.nxt = n
        else:
            self.head = n
        self.tail = n

    def dequeue(self):
        if not self.head:
            raise IndexError("file vide")
        v = self.head.v
        self.head = self.head.nxt
        if not self.head:
            self.tail = None          # ne pas oublier
        return v

q = LinkedQueue()
q.enqueue(1)
q.enqueue(2)
assert q.dequeue() == 1 and q.dequeue() == 2
q.enqueue(3)
assert q.dequeue() == 3
```

**Raisonnement.** On entre par `tail`, on sort par `head`. **Complexité :** O(1) par opération, espace O(n).

### Exercice 11 : fusionner deux listes chaînées triées

**Énoncé.** Fusionner deux listes triées en réutilisant leurs nœuds.
**Exemple.** `1->4` et `2->3` donnent `1->2->3->4`.
*Indice : un nœud factice au début.*

```python
def fusionner(a, b):
    factice = fin = Node(None)
    while a and b:
        if a.v <= b.v:
            fin.nxt, a = a, a.nxt
        else:
            fin.nxt, b = b, b.nxt
        fin = fin.nxt
    fin.nxt = a or b                  # le reste
    return factice.nxt

def vers_liste(n):
    res = []
    while n:
        res.append(n.v)
        n = n.nxt
    return res

r = fusionner(Node(1, Node(4)), Node(2, Node(3)))
assert vers_liste(r) == [1, 2, 3, 4]
```

**Raisonnement.** On rattache toujours le plus petit des deux fronts. **Complexité :** O(n + m) temps, O(1) espace auxiliaire.

## Niveau 4 — Arbres et graphes

### Exercice 12 : parcourir un arbre niveau par niveau

**Énoncé.** Renvoyer une liste par niveau. Un nœud est un tuple `(valeur, gauche, droite)`.
**Exemple.** `(1, (2, (4, None, None), None), (3, None, None))` donne `[[1], [2, 3], [4]]`.
*Indice : mesurer la file avant chaque niveau.*

```python
from collections import deque

def par_niveaux(racine):
    if racine is None:
        return []
    res, file = [], deque([racine])
    while file:
        niveau = []
        for _ in range(len(file)):
            val, g, d = file.popleft()
            niveau.append(val)
            if g:
                file.append(g)
            if d:
                file.append(d)
        res.append(niveau)
    return res

arbre = (1, (2, (4, None, None), None), (3, None, None))
assert par_niveaux(arbre) == [[1], [2, 3], [4]]
```

**Raisonnement.** La taille de la file au début du tour est le nombre de nœuds du niveau. **Complexité :** O(n) temps et espace.

### Exercice 13 : k-ième plus grand élément

**Énoncé.** Trouver le k-ième plus grand (doublons comptés), avec 1 ≤ k ≤ n.
**Exemple.** `[3,2,1,5,6,4]`, `k = 2` donne `5`.
*Indice : un tas-min de taille k.*

```python
import heapq

def kieme_plus_grand(t, k):
    tas = t[:k]
    heapq.heapify(tas)
    for v in t[k:]:
        if v > tas[0]:
            heapq.heapreplace(tas, v)      # retire le min, ajoute v
    return tas[0]

assert kieme_plus_grand([3, 2, 1, 5, 6, 4], 2) == 5
```

**Raisonnement.** Le tas contient les k plus grands vus ; le plus petit d'entre eux est la réponse. **Complexité :** O(n log k) temps, O(k) espace.

### Exercice 14 : parcourir un graphe et compter les composantes

**Énoncé.** Compter les groupes connectés d'un graphe non orienté.
**Exemple.** `{0:[1], 1:[0], 2:[], 3:[4], 4:[3]}` donne `3`.
*Indice : un nouveau parcours à chaque sommet non vu.*

```python
def composantes(g):
    vus, total = set(), 0
    for depart in g:
        if depart in vus:
            continue
        total += 1
        vus.add(depart)
        pile = [depart]
        while pile:
            u = pile.pop()
            for v in g[u]:
                if v not in vus:
                    vus.add(v)
                    pile.append(v)
    return total

assert composantes({0: [1], 1: [0], 2: [], 3: [4], 4: [3]}) == 3
```

**Raisonnement.** Chaque parcours absorbe toute une composante. **Complexité :** O(V + E) temps, O(V) espace.

### Exercice 15 : détecter un cycle dans un graphe orienté

**Énoncé.** Le graphe contient-il un cycle ?
**Exemple.** `{0:[1], 1:[2], 2:[0]}` donne `True`.
*Indice : trois états.*

```python
def cycle_oriente(g):
    BLANC, GRIS, NOIR = 0, 1, 2
    etat = {u: BLANC for u in g}

    def visiter(u):
        etat[u] = GRIS                    # en cours d'exploration
        for v in g[u]:
            if etat[v] == GRIS:           # retour sur le chemin actuel
                return True
            if etat[v] == BLANC and visiter(v):
                return True
        etat[u] = NOIR                    # terminé
        return False

    return any(etat[u] == BLANC and visiter(u) for u in g)

assert cycle_oriente({0: [1], 1: [2], 2: [0]})
assert not cycle_oriente({0: [1, 2], 1: [2], 2: []})
```

**Raisonnement.** Revoir un nœud NOIR n'est pas un cycle ; revoir un nœud GRIS en est un. **Complexité :** O(V + E) temps, O(V) espace.

### Exercice 16 : détecter un cycle dans un graphe non orienté

**Énoncé.** Même question avec une liste d'arêtes sur `n` sommets.
**Exemple.** `3`, `[(0,1),(1,2),(2,0)]` donne `True`.
*Indice : Union-Find.*

```python
def cycle_non_oriente(n, aretes):
    parent = list(range(n))

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    for a, b in aretes:
        ra, rb = find(a), find(b)
        if ra == rb:
            return True
        parent[ra] = rb
    return False

assert cycle_non_oriente(3, [(0, 1), (1, 2), (2, 0)])
assert not cycle_non_oriente(3, [(0, 1), (1, 2)])
```

**Raisonnement.** Relier deux sommets déjà connectés ferme une boucle. **Complexité :** avec compression seule, O(log n) amorti par arête ; espace O(n).

## Niveau 5 — Problèmes combinés

### Exercice 17 : médiane d'un flux

**Énoncé.** Ajouter des nombres un à un et donner la médiane à tout moment.
**Exemple.** 5, 2, 8 donne la médiane 5.
*Indice : deux tas.*

```python
class Mediane:
    def __init__(self):
        self.bas = []      # max heap (opposés) : petite moitié
        self.haut = []     # min heap : grande moitié

    def ajouter(self, x):
        heapq.heappush(self.bas, -x)
        heapq.heappush(self.haut, -heapq.heappop(self.bas))
        if len(self.haut) > len(self.bas):
            heapq.heappush(self.bas, -heapq.heappop(self.haut))

    def valeur(self):                      # au moins un élément requis
        if len(self.bas) > len(self.haut):
            return -self.bas[0]
        return (-self.bas[0] + self.haut[0]) / 2

m = Mediane()
for x in (5, 2, 8):
    m.ajouter(x)
assert m.valeur() == 5
m.ajouter(9)
assert m.valeur() == 6.5
```

**Raisonnement.** Les deux sommets encadrent le milieu. **Complexité :** ajout O(log n), lecture O(1), espace O(n).

### Exercice 18 : nombre d'îles

**Énoncé.** Dans une grille de `1` (terre) et `0` (eau), compter les îles (voisinage sans diagonale).
**Exemple.** `["110", "010", "001"]` donne `2`.
*Indice : la grille est un graphe.*

```python
def nombre_iles(grille):
    if not grille:
        return 0
    H, L = len(grille), len(grille[0])
    vus, total = set(), 0
    for i in range(H):
        for j in range(L):
            if grille[i][j] == "1" and (i, j) not in vus:
                total += 1
                vus.add((i, j))
                file = deque([(i, j)])
                while file:
                    x, y = file.popleft()
                    for a, b in ((x+1, y), (x-1, y), (x, y+1), (x, y-1)):
                        if (0 <= a < H and 0 <= b < L
                                and grille[a][b] == "1" and (a, b) not in vus):
                            vus.add((a, b))
                            file.append((a, b))
    return total

assert nombre_iles(["110", "010", "001"]) == 2
```

**Raisonnement.** Set + file + BFS. **Complexité :** O(H·L) temps et espace.

### Exercice 19 : plus longue sous-chaîne sans répétition

**Énoncé.** Donner sa longueur.
**Exemple.** `"abcabcbb"` donne `3`.
*Indice : fenêtre glissante et dictionnaire.*

```python
def plus_longue(s):
    derniere = {}                  # caractère -> dernier indice
    debut = meilleur = 0
    for i, c in enumerate(s):
        if c in derniere and derniere[c] >= debut:
            debut = derniere[c] + 1
        derniere[c] = i
        meilleur = max(meilleur, i - debut + 1)
    return meilleur

assert plus_longue("abcabcbb") == 3
assert plus_longue("abba") == 2
```

**Raisonnement.** La fenêtre reste sans doublon ; son début ne recule jamais. **Complexité :** O(n) temps, O(u) espace.

### Exercice 20 : ordre de compilation

**Énoncé.** `n` modules et des paires `(avant, après)`. Donner un ordre valide (le plus petit numéro disponible d'abord), ou `None` s'il y a un cycle.
**Exemple.** `4`, `[(2,0),(1,0),(0,3)]` donne `[1, 2, 0, 3]`.
*Indice : degrés entrants et tas.*

```python
def ordre(n, deps):
    g = [[] for _ in range(n)]
    degre = [0] * n
    for a, b in deps:
        g[a].append(b)
        degre[b] += 1
    tas = [i for i in range(n) if degre[i] == 0]
    heapq.heapify(tas)
    res = []
    while tas:
        u = heapq.heappop(tas)
        res.append(u)
        for v in g[u]:
            degre[v] -= 1
            if degre[v] == 0:
                heapq.heappush(tas, v)
    return res if len(res) == n else None

assert ordre(4, [(2, 0), (1, 0), (0, 3)]) == [1, 2, 0, 3]
assert ordre(2, [(0, 1), (1, 0)]) is None
```

**Raisonnement.** Liste d'adjacence + degrés + tas. **Complexité :** O((n + e) + n log n), e = nombre de dépendances ; espace O(n + e).

# PARTIE 8 — Préparation aux QCM et entretiens

## 8.1 QCM (40 questions)

Sauf mention « (plusieurs réponses) », une seule réponse est correcte. Sauf précision, les complexités des tables de hachage sont **moyennes**. Les corrections sont en section 8.2.

### Niveau débutant

**Q1.** Quel type est immuable ?
A) `list`  B) `dict`  C) `tuple`  D) `set`

**Q2.** Que crée `x = {}` ?
A) un set vide  B) un dict vide  C) un tuple vide  D) une erreur

**Q3.** Lequel est un tuple ?
A) `(1)`  B) `[1]`  C) `{1}`  D) `1,`

**Q4.** Après `a = [1]; b = a; b.append(2)`, que vaut `a` ?
A) `[1]`  B) `[2]`  C) `[1, 2]`  D) une erreur

**Q5.** Complexité de `t[i]` sur une `list` ?
A) O(1)  B) O(log n)  C) O(n)  D) O(i)

**Q6.** Quelle règle suit une pile ?
A) FIFO  B) LIFO  C) priorité  D) aléatoire

**Q7.** Quels objets peuvent être clés d'un dict ? (plusieurs réponses)
A) `"a"`  B) `(1, 2)`  C) `[1, 2]`  D) `frozenset({1})`

**Q8.** Que renvoie `[3, 1, 2].sort()` ?
A) `[1, 2, 3]`  B) `[3, 1, 2]`  C) `True`  D) `None`

**Q9.** Complexité de `x in ma_liste` au pire ?
A) O(1)  B) O(n)  C) O(log n)  D) O(n²)

**Q10.** Que vaut `len({1, True, 1.0})` ?
A) 3  B) 2  C) 0  D) Toutes les réponses sont fausses

### Niveau intermédiaire

**Q11.** Meilleure structure pour une file FIFO dans un seul thread ?
A) `list` avec `pop(0)`  B) `deque`  C) `set`  D) `tuple`

**Q12.** Que se passe-t-il lors d'une collision dans un `dict` CPython ?
A) l'ancienne clé est écrasée  B) une exception est levée  C) une autre case est sondée  D) Toutes les réponses sont fausses

**Q13.** Quelles affirmations sont vraies ? (plusieurs réponses)
A) `a == b` implique `a is b`  B) `a is b` compare les identités  C) deux listes égales peuvent être des objets différents  D) `x is None` est la forme recommandée

**Q14.** Après `a = [[0]]; b = a.copy(); a[0].append(1)`, que vaut `b` ?
A) `[[0]]`  B) `[[0, 1]]`  C) `[0, 1]`  D) `[]`

**Q15.** Complexité de `heapq.heapify` sur n éléments ?
A) O(log n)  B) O(n)  C) O(n log n)  D) O(n²)

**Q16.** Dans un tas-min stocké en tableau, le parent de l'indice 5 est à l'indice :
A) 1  B) 2  C) 3  D) 4

**Q17.** Quel parcours d'un BST donne les valeurs triées ?
A) préfixe  B) postfixe  C) par niveaux  D) infixe

**Q18.** Recherche dans un BST non équilibré, au pire ?
A) O(1)  B) O(log n)  C) O(n)  D) O(n log n)

**Q19.** Quelle structure utilise BFS ?
A) file  B) pile  C) trie  D) arbre AVL

**Q20.** Mémoire d'une matrice d'adjacence ?
A) O(V)  B) O(E)  C) O(V + E)  D) O(V²)

**Q21.** Qu'affiche `f()` la **deuxième** fois avec `def f(a=[]): a.append(1); return len(a)` ?
A) 1  B) 2  C) 0  D) une erreur

**Q22.** Quelles opérations sont O(1) (amorti compris) ? (plusieurs réponses)
A) `list.append`  B) `list.insert(0, x)`  C) `deque.appendleft`  D) `list.pop()`

**Q23.** Que vaut `t` après `t = [[]] * 3; t[0].append(7)` ?
A) `[[7], [], []]`  B) `[[7], [7], [7]]`  C) `[7, 7, 7]`  D) une erreur

**Q24.** Complexité pour construire un set à partir de n éléments ?
A) O(1)  B) O(log n)  C) O(n)  D) O(n log n)

**Q25.** Quelle affirmation sur un tas-min est vraie ?
A) le tableau est trié  B) la recherche est O(log n)  C) le maximum est à la racine  D) Toutes les réponses sont fausses

### Niveau avancé

**Q26.** Complexité de ce code ? `i = n` puis `while i > 1: i //= 2`
A) O(1)  B) O(log n)  C) O(n)  D) O(n/2)

**Q27.** Complexité ? `for x in a:` puis `if x in b:` avec a et b des listes de taille n
A) O(n)  B) O(n log n)  C) O(n²)  D) O(2ⁿ)

**Q28.** Dijkstra classique exige :
A) un arbre  B) des poids non négatifs  C) un graphe sans cycle  D) un graphe non orienté

**Q29.** Un Bloom filter classique peut produire : (plusieurs réponses)
A) des faux positifs  B) des faux négatifs  C) des vrais négatifs  D) des vrais positifs

**Q30.** Quelle combinaison donne un LRU en O(1) ?
A) tas + set  B) dict + liste doublement chaînée  C) deux piles  D) liste triée

**Q31.** Dans un AVL, la différence de hauteur autorisée entre les sous-arbres est au plus :
A) 0  B) 1  C) 2  D) log n

**Q32.** Recherche d'un mot de longueur L dans un trie de N mots ?
A) O(N)  B) O(N·L)  C) O(L)  D) O(log N)

**Q33.** Un Fenwick Tree permet des sommes préfixes et mises à jour en :
A) O(1) et O(1)  B) O(log n) et O(log n)  C) O(n) et O(1)  D) O(1) et O(n)

**Q34.** Pourquoi la pile monotone « prochain plus grand » est-elle O(n) ?
A) elle trie d'abord  B) le `while` ne s'exécute jamais deux fois  C) chaque élément est empilé et dépilé au plus une fois  D) elle utilise un hash

**Q35.** Quelles structures permettent de détecter un cycle dans un graphe non orienté ? (plusieurs réponses)
A) Union-Find  B) DFS avec suivi du parent  C) BFS avec suivi du parent  D) Fenwick Tree seul

**Q36.** Coût au pire d'une recherche dans un `dict` ?
A) O(1) garanti  B) O(log n)  C) O(n)  D) O(n²)

**Q37.** Le nombre de sous-ensembles d'un ensemble de n éléments est :
A) n  B) n²  C) n!  D) 2ⁿ

**Q38.** Combien d'arêtes au maximum dans un graphe simple non orienté de V sommets ?
A) V - 1  B) V  C) V(V-1)/2  D) V²

**Q39.** Que produit `hash((1, [2]))` ?
A) un entier  B) `None`  C) `TypeError`  D) `KeyError`

**Q40.** Quelles affirmations sont vraies ? (plusieurs réponses)
A) un tas binaire est un arbre complet  B) tout arbre binaire est un BST  C) `deque[i]` au milieu est toujours O(1)  D) un arbre de n ≥ 1 nœuds a n - 1 arêtes

## 8.2 Corrections des QCM

| Q | Réponse | Explication |
|---|---|---|
| 1 | C | Un tuple ne se modifie pas. |
| 2 | B | Le set vide s'écrit `set()`. |
| 3 | D | La virgule crée le tuple. |
| 4 | C | Les deux noms désignent le même objet. |
| 5 | A | Calcul direct de l'adresse. |
| 6 | B | Dernier entré, premier sorti. |
| 7 | A, B, D | Une liste n'est pas hashable. |
| 8 | D | Le tri est sur place. |
| 9 | B | Il faut parfois tout parcourir. |
| 10 | D | La réponse est 1, car les trois valeurs sont égales. |
| 11 | B | `popleft` est O(1). |
| 12 | C | Adressage ouvert. |
| 13 | B, C, D | L'égalité n'implique pas l'identité. |
| 14 | B | La sous-liste est partagée. |
| 15 | B | La somme des descentes est linéaire. |
| 16 | B | (5 - 1) // 2 = 2. |
| 17 | D | Gauche, nœud, droite. |
| 18 | C | L'arbre peut être une chaîne. |
| 19 | A | FIFO, niveau par niveau. |
| 20 | D | Une case par paire de sommets. |
| 21 | B | La liste par défaut est conservée. |
| 22 | A, C, D | L'insertion en tête décale tout. |
| 23 | B | Trois références vers la même liste. |
| 24 | C | n insertions O(1) en moyenne. |
| 25 | D | Non trié, recherche O(n), racine = minimum. |
| 26 | B | Division par 2 à chaque tour. |
| 27 | C | Chaque `in` sur une liste coûte O(n). |
| 28 | B | Un poids négatif peut invalider un choix déjà fait. |
| 29 | A, C, D | Jamais de faux négatif. |
| 30 | B | Recherche et déplacement en O(1). |
| 31 | B | Définition de l'AVL. |
| 32 | C | Une étape par caractère. |
| 33 | B | On saute de bloc en bloc. |
| 34 | C | Au plus n dépilements au total. |
| 35 | A, B, C | Fenwick sert aux cumuls. |
| 36 | C | Cas de collisions massives. |
| 37 | D | Chaque élément est pris ou non. |
| 38 | C | Nombre de paires distinctes. |
| 39 | C | La liste interne n'est pas hashable. |
| 40 | A, D | Un BST impose un ordre ; le milieu d'une deque est O(n). |

**Barème indicatif** : moins de 20, relire les parties 1 et 2 ; de 20 à 32, retravailler les parties 3 et 4 ; au-delà, passer aux exercices de niveau 5.

## 8.3 Questions pièges sur Python

Pour chaque cas, devinez le résultat avant de lire la ligne `assert` qui le donne.

```python
# 1. += sur une liste modifie ; + crée une nouvelle liste
a = [1]; b = a; a += [2]
assert b == [1, 2]
a = [1]; b = a; a = a + [2]
assert b == [1]

# 2. Un tuple « modifié »... avec une erreur quand même
t = ([1],)
try:
    t[0] += [2]
except TypeError:
    pass
assert t == ([1, 2],)

# 3. Les lambdas capturent la variable, pas sa valeur
fs = [lambda: i for i in range(3)]
assert [f() for f in fs] == [2, 2, 2]
fs = [lambda i=i: i for i in range(3)]
assert [f() for f in fs] == [0, 1, 2]

# 4. Une tranche hors limites ne lève pas d'erreur
assert [1, 2][10:] == []

# 5. Les flottants sont approchés
assert 0.1 + 0.2 != 0.3

# 6. any et all sur une séquence vide
assert all([]) is True and any([]) is False

# 7. Un générateur ne se consomme qu'une fois
g = (x for x in range(3))
assert sum(g) == 3 and sum(g) == 0
```

## 8.4 Questions sur Big O

1. **Que vaut O(2n + 100) ?** O(n) : constantes ignorées.
2. **Deux boucles successives sur n ?** O(n), pas O(n²).
3. **`for i in range(n): for j in range(i)` ?** n(n-1)/2 opérations, donc O(n²).
4. **Boucle sur n avec recherche dichotomique à chaque tour ?** O(n log n).
5. **Fibonacci récursif naïf ?** Exponentiel (borne O(2ⁿ)), O(n) avec mémoïsation.
6. **`for x in t: s.add(x)` ?** O(n) en moyenne, O(n²) au pire.
7. **`while t: t.pop(0)` ?** O(n²). Avec `deque.popleft`, O(n).
8. **Trier puis parcourir ?** O(n log n) + O(n) = O(n log n).

## 8.5 Questions de comparaison

- **`dict` ou liste de paires ?** `dict` dès qu'on cherche par clé : O(1) moyen contre O(n).
- **Tas ou tri complet pour le top-k ?** Tas si k est petit devant n : O(n log k).
- **BFS ou DFS pour le trajet avec le moins d'étapes ?** BFS.
- **BST équilibré ou table de hachage ?** Arbre pour l'ordre et les intervalles ; hachage pour l'accès exact.
- **Trie ou `set` de mots ?** Trie pour les préfixes.
- **Union-Find ou DFS ?** Union-Find si les connexions s'ajoutent progressivement.

## 8.6 Questions techniques d'entretien

**« Vous devez traiter 10 millions d'identifiants et repérer les répétitions. »**
Un `set` si tout tient en mémoire, en O(n). Sinon, partitionner par hachage sur disque et traiter chaque partie. Un Bloom filter peut préfiltrer, mais ses réponses positives doivent être vérifiées.

**« Concevez l'historique annuler / rétablir. »**
Deux piles. Annuler déplace l'action vers la pile « rétablir » ; une nouvelle action vide cette dernière.

**« Concevez l'autocomplétion des recherches populaires. »**
Un trie pour les préfixes, avec pour chaque nœud (ou à la demande) les meilleures suggestions, sélectionnées avec un tas.

**« Pourquoi `dict` consomme-t-il plus de mémoire qu'une liste ? »**
Il stocke les clés, les valeurs, les hash et une table d'indices volontairement peu remplie.

**« `list` est-elle une liste chaînée ? »**
Non, c'est un tableau dynamique de références.

**« Comment répondre à un problème inconnu ? »**
Une méthode en cinq temps : reformuler et demander les contraintes ; donner un exemple ; proposer une solution simple et sa complexité ; identifier l'opération coûteuse et la structure qui l'accélère ; coder puis tester les cas limites (vide, un élément, doublons).

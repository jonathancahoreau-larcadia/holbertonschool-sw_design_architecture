======================================================================
README - Design Patterns
======================================================================

INTRODUCTION
------------
Écrire des classes n’est qu’une partie de la programmation orientée
objet. Le véritable défi consiste à répartir correctement les
responsabilités entre les objets afin que le système reste :

- compréhensible
- maintenable
- extensible

Dans les applications réelles (systèmes de notification, APIs,
plateformes de paiement, interfaces utilisateur, CMS), plusieurs
problèmes de conception reviennent constamment :

1. Comment créer des objets sans disperser la logique de construction ?
2. Comment permettre à une partie du système de réagir à une autre sans
   créer un couplage fort ?
3. Comment étendre un comportement sans modifier du code existant ou
   multiplier les sous-classes ?

Ces questions relèvent du design, pas de la syntaxe.

----------------------------------------------------------------------
QU’EST-CE QU’UN DESIGN PATTERN ?
--------------------------------
Un design pattern est une solution réutilisable à un problème de
conception récurrent. Ce n’est pas un code à copier, mais une structure
d’interactions et de responsabilités qui a fait ses preuves.

Un pattern aide à répondre à trois questions :

- Quel problème est résolu ?
- Quels rôles jouent les classes ou objets impliqués ?
- Pourquoi cette structure facilite-t-elle l’évolution du système ?

----------------------------------------------------------------------
CATÉGORIES DE PATTERNS
----------------------

1. CREATIONAL PATTERNS
   --------------------
   Ces patterns se concentrent sur la manière dont les objets sont
   créés. Leur objectif est d’éviter que la logique d’instanciation ne
   soit dispersée ou trop complexe.

2. BEHAVIORAL PATTERNS
   --------------------
   Ces patterns définissent comment les objets communiquent entre eux.
   Ils permettent de réduire le couplage et de clarifier les
   responsabilités.

3. STRUCTURAL PATTERNS
   --------------------
   Ces patterns décrivent comment les objets sont assemblés pour former
   des structures plus grandes. Ils facilitent la composition de
   systèmes flexibles et réutilisables.

----------------------------------------------------------------------
OBJECTIF DU PROJET
------------------
Le but n’est pas de mémoriser les noms des patterns, mais de comprendre :

- pourquoi un pattern résout un problème donné
- comment il organise les responsabilités
- en quoi il améliore la maintenabilité et l’extensibilité du système

L’objectif final : développer une intuition de design qui dépasse la
simple écriture de classes.

----------------------------------------------------------------------
CONCLUSION
----------
Les design patterns sont des outils conceptuels puissants. Ils permettent
de construire des systèmes plus clairs, plus robustes et plus faciles à
faire évoluer. Comprendre quand et pourquoi les utiliser est essentiel
pour tout développeur orienté objet.

======================================================================

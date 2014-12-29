**### IDEA**

As the concept of abstract algebra and group theory is very diverse, I would like to turn my focus to implementing some of the basic and core functionalities during the summers. The idea is to be able to represent finite and finitely presented groups in sympy so that these can be inherited by more complex group objects that I(or someone else) might implement after the summers. 
Some amount of work regarding permutation groups has been done already but we do not have a proper way to represent a group.
I would start of by creating a generic Group object which might be inherited by the already existing groups(including permutation groups) in sympy retaining their functionality. Even Though theoretically groups subclass magmas and semi-groups(as done in GAP.), I would like to ignore this structure and present groups as the basic objects for abstract algebra since these are the most commonly used.

**### IMPLEMENTATION**

Finitely presented groups:
properties of FP groups
functions on FP groups - homomorphisms and isomorphisms
algorithms on FP groups

First free groups have to be implemented:
how do you generate a free group ? group generators ??

The cyclic group is defined but only for permutation moreover its not a class. These kinds of groups should subclass from Finitely represented groups

Galios Group - polys
CayleyGraph representations for the existing groups
General Linear Group - Matrices

Properties of a Group
is_abelian
is_finite
is_multiplicative
order
quotient
...
Functions on Group
is_Group

Every finite group can be represented as a finitely presented group.
Representing finitely represented group:
Creating FRG
Finitely presented groups are created as quotient groups of Free groups.
f = FG(“a”, “b”)

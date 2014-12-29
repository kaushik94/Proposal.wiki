## **IDEA**

As the concept of abstract algebra and group theory is very diverse, I would like to turn my focus to implementing some of the basic and core functionalities during the summers. The idea is to be able to represent finite and finitely presented groups in sympy so that these can be inherited by more complex group objects that I(or someone else) might implement after the summers. 
Some amount of work regarding permutation groups has been done already but we do not have a proper way to represent a group.

## **IMPLEMENTATION**
**note: the context of implementation is strictly specific to finite groups. Infinite groups(though a few of them hard-coded) are not supported.**

Even Though theoretically groups subclass `magmas` and `semi-groups`( as done in GAP ), I would like to ignore this structure and present groups as the basic objects for abstract algebra since these are the most commonly used.

### **Group class **
A generic group class from where other complex group structures can subclass from eg, `FreeGroup`, `Galios group`, `Lie Groups`, `Mathieu groups` etc.
An abstract representation or declaration is possible like for example:
```
>>> from Group import Group, AbelianGroup
>>> g = Group()
>>> g
<Group.Group instance at 0x7fee2e1583f8>
>>> a = AbelianGroup()
>>> a.is_abelian
True
>>> a.is_finite
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "Group.py", line 11, in is_finite
    raise NotImplementedError()
NotImplementedError
```
Properties of the Group class
* is_finite
* is_abelian
* is_multiplicative
* order
* elements
* relations

Functions on Group
* is_Group

### Finitely presented groups:
First free groups have to be implemented:
Every finite group can be represented as a finitely presented group.
Representing finitely represented group:
Creating FRG
Finitely presented groups are created as quotient groups of Free groups.
f = FG(“a”, “b”)

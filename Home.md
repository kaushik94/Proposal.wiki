## **IDEA**

As the concept of abstract algebra and group theory is very diverse, I would like to turn my focus to implementing some of the basic and core functionalities during the summers. The idea is to be able to represent finite and finitely presented groups in sympy so that these can be inherited by more complex group objects that I(or someone else) might implement after the summers. 
Some amount of work regarding permutation groups has been done already but we do not have a proper way to represent a group.

## **IMPLEMENTATION**
**note: the context of implementation is strictly specific to finite groups. Infinite groups(though a few of them hard-coded) are not supported.**

Even Though theoretically groups subclass `magmas` and `semi-groups`( as done in GAP ), I would like to ignore this structure and present groups as the basic objects(Group objects are constructed from group elements which would work like symbols with assumptions in sympy currently) for abstract algebra since these are the most commonly used.

### Group class
A generic group class from where other complex group structures can subclass from eg, `FreeGroup`, `Galios group`, `Lie Groups`, `Mathieu groups` etc. A generic Group element class which works behind the scenes and inherits from sympy `Symbol`
An abstract representation or declaration is possible like for example:

**representation of a group class**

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
### Finitely presented groups:
Every finite group can be represented as a finitely presented group.
Representing finitely represented group:
Finitely presented groups are created as quotient groups of Free groups.

**Representing Free Groups:**
A free group is can be constructed from group elements or by specifying the number of elements in the group.
Like for example:
```
>>> from Group import FreeGroup
>>> G = FreeGroup(3)
>>> print G
Free Group on generators: e0, e1, e2, e3 ...
```
Or alternatively by passing a list of names of group elements like for example:
```
>>> from Group import FreeGroup
>>> G = FreeGroup(['a', 'b', 'c'])
>>> print G
Free Group on generators: a b c
```
**Representing Finitely Presented Groups**
```
>>> from Group import FreeGroup, FinitelyPresentedGroup
>>> F = FreeGroup(['a', 'b', 'c'])
>>> a, b, c = F.generators()
>>> print F/ [a**2/b, c**3]
Finitely presented Group on : < a b c | a**2/b c**3 >
```
**properties of a finitely presented group**
* is_finite
* is_abelian
* is_multiplicative
* order
* category
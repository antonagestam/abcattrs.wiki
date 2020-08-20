PEP XXX -- Introducing Abstract Class Attributes

# Abstract

This PEP introduces a qualifier to mark attributes of abstract base classes as
abstract.

# Motivation

Since the introduction of ABCs in PEP 3119 Python has received support for
variable annotations in PEP 483. There is currently only support for defining
abstract properties of classes, but no way to mandate that a class must have an
attribute to implement an ABC. Using variable annotations to specify that a
class attribute is abstract and must be implemented by non-abstract subclasses
creates a powerful tool for framework authors and libraries.

# Rationale

- NamedTuple uses annotations in a similar way.
- ABCs can specify abstract properties and abstract classmethods.

# Specification

A new qualifier is introcuced to the abc module, `abc.Abstract`.

`abc.ABCMeta.__new__` (or `abc.ABC.__init_subclass__`) is altered to add a
check comparing the variable annotations of an ABC with its implementing
subclass and errors if definitions are missing.

Type checkers should raise errors when a non-abstract subclass does not
implement all abstract class attributes.

`cls.__abstract_attributes__` is introduced to expose the feature to tool
implementors?

```
import abc


class A(abc.ABC):
    foo: abc.Abstract[int]


# Subclassing A without defining foo gives a runtime error
class B(A):
    ...
```

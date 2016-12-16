# Bindings
## Description
Binds are unidirectional mappings among values. Each time a value changes, the bind propagates the changes to the target value.

If the target value needs some conversion, you can apply a map operation, which receives a function that transforms the value. Bindings are strongly typed, so you need to apply type conversions as well.

The [Bind](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/impl/bind/Bind.java) class provides a DSL for creating such binds. The [IterableBind](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/impl/bind/IterableBind.java) class is a shortcut for binding iterables: it applies the mapped function to each element in the iterable.

The way in which binds are created is really simple: just observers are added for each step in the value transformation chain. If you change some value in some way that it does not triggers the observable notification, you can force the bind to be updated by calling `notifyObservers()` on the source value. 

## Examples
[BindTests](../blob/master/org.nibiru.model.core/src/test/java/org/nibiru/model/core/impl/bind/BindTests.java) shows some examples of how to implement bindings.

# Types
## API
The basic building block is the [Type](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/api/Type.java) interface. Any defined data type must implement it. The [ComplexType](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/api/ComplexType.java) interface add the ability to define a set of properties ([Property](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/api/Property.java)) belonging to the type.

The separation between complex and simple types is more related to platforms issues than to design aspect. Some platforms, such as [GWT](http://www.gwtproject.org/), does not provide reflection capabilities. So, implementing a reflection based complex type would not be possible. However, simple types are still helpful. Keeping the interfaces separated helps to implement just what is needed.

## Implementations
### Java class
[JavaType](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/impl/java/JavaType.java) provides a wrapper for building types over an standard Java class. [JavaComplexType](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/impl/java/JavaComplexType.java) does the same for complex types, using reflection to wrap class fields into properties.

### Dynamic types
The [DynamicType](../blob/master/org.nibiru.model.core/src/main/java/org/nibiru/model/core/impl/dynamic/DynamicType.java) allows defining complex types in runtime. Its properties are backed in a Map, so no Java class is needed to reflect its structure.

### Subclassing
You could extend any type implementation to add metadata. For example, you could use it for building a CRUD engine, adding metadata for validation, labels, etc.

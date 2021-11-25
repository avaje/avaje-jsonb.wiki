## @Json

Put `@Json` on types that we want to serialize to/from json.

__Example__
```java
@Json
public class Customer {
 ...
}
```

Types with `@Json` are picked up by `avaje-jsonb-generator` at compile time and a JsonAdapter
 is generated as java source code typically in `target/generated-sources/annotations`.

### Constructors

The types can be a `record` or `class` and have constructors. When types do not have a default 
constructor (e.g. `record` types) then the generated code will use the constructor. Fields 
in the constructor do not need or use setter methods.

__Example record - all fields set via constructor__
```java
@Json
public record Address (String street, String suburb, City city) { }
```
All the fields of `record` types are set via constructor - no setters here.

When a class has a constructor like the City example below, then fields in 
the constructor do not need or use a setter method. We only need a setter method
for fields that are not in the constructor.

__Example class with constructor__
```java
@Json
public class City {
  UUID id;
  String name;
  String zone;

  public City(UUID id, String name) {
    this.id = id;
    this.name = name;
  }
  
  public setZone(String zone) {
    this.zone = zone;
  }
  // plus getters ...
}
```
In the example above the `id` and `name` fields are set via constructor and only `zone` is set via setter method.

### Setter methods

Fields that are not set via the constructor need to have a setter methods. 
There are 4 styles of setter methods that `avaje-jsonb-generator` will find.

__Examples of setter methods__
```java
// traditional setter
public void setSuburb(String suburb) {
  this.suburb = suburb;
}
```

```java
// accessor style setter
public void suburb(String suburb) {
  this.suburb = suburb;
}
```

```java
// fluid traditional setter
public Address setSuburb(String suburb) {
  this.suburb = suburb;
  return this;
}
```


```java
// fluid accessor style setter
public Address suburb(String suburb) {
  this.suburb = suburb;
  return this;
}
```


### Naming convention

We can specify a naming convention via the `naming` attribute of `@Json`.
This naming convention translates field names to json property names.
The result of changing the naming convention can be seen in the generated 
JsonAdapter code.

__Example__

```java
@Json(naming = LowerHyphen)
public class Customer {
...
}
```

The Naming options are below with the default of `Match`.

```java
  enum Naming {
    Match,
    LowerHyphen,
    LowerUnderscore,
    LowerSpace,
    UpperCamel,
    UpperHyphen,
    UpperUnderscore,
    UpperSpace
  }
```


## @Json.Import 

When we are unable to or do not wish to put `@Json` on the types we can use `@Json.Import`.

We can put `@Json.Import` on a package or type and specify the types to generate a JsonAdapter for.

__Example__
```java
@Json.Import({Customer.class, Address.class, Order.class})
package org.example;
```

## @Json.Property

We can override the json property name using `@Json.Property`

__Example__
```java
@Json.Property("Some Other Name")
```


## @Json.Ignore

We can exclude a field from json serialisation using `@Json.Ignore`

__Example - Exclude from both serialization and de-serialization__
```java
  @Json.Ignore
  private String mySecret;
```

__Example - Exclude from de-serialization only__
```java
  @Json.Ignore(serialize = true)
  private String mySecret2;
```

__Example - Exclude from serialization only__
```java
  @Json.Ignore(deserialize = true)
  private String mySecret3;
```

## @Json.Unmapped

We can use `@Json.Unmapped` to collect unmapped json during de-serialization and 
include it in serialization.

The `@Json.Unmapped` annotation must be on a field of type `Map<String,Object>`

__Example unmapped__
```java
  @Json.Unmapped
  Map<String,Object> unmapped
```


## @Json.Value

We can use `@Json.Value` on Enum types to specify a method that provides the values
that will be used to serialise to/from json. If the method returns a `int` type then
it will be treated as json int and otherwise be treated as json string values.

In the example below the values used in the json content is `"one value"` and `"two value"`
rather than the usual `"ONE"` and `"TWO"`. 

__Example__
```java
public enum MyEnum {

  ONE("one value"),
  TWO("two value");

  final String val;

  MyEnum(String val) {
    this.val = val;
  }

  @Json.Value
  public String value() {
    return val;
  }
}
```

__Example using int values__

In this example the method has a return type of `int` and is treated as json int.

```java
public enum MyOtherEnum {

  ONE(42),
  TWO(43);

  final int val;

  MyOtherEnum(int val) {
    this.val = val;
  }

  @Json.Value
  public int toJsonValue() {
    return val;
  }
}
```

## @Json.Subtype

For mapping polymorphic types we specify on the parent type a `@Json.Subtype` for each 
concrete sub-type that can represent that type.

__Example__
```java
@Json
@Json.SubType(type = Car.class, name = "CAR")
@Json.SubType(type = Truck.class, name = "TRUCK")
public abstract class Vehicle {
 ...
```

By default the "type property" that specifies the type in json is `@type`.
Use `@Json(typeProperty=...)` to specify the name of the type property.

```java
@Json(typeProperty = "dtype")
@Json.SubType(type = Cat.class)
@Json.SubType(type = Dog.class)
public interface Animal {
```
Note that there is a current limitation that polymorphic types do not yet support "Json Views".






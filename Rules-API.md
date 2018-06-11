## Usage

For a given field of type `DefaultFieldInfo`, it will delegate the
corresponding condition of type `DefaultCondition`. For example, when you call
`DefaultFieldInfo#isNull`, it delegate the rest of the DSL to
`DefaultCondition#isNull`.

## API

### Basic rules

#### `DefaultCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/DefaultCondition.html))

Rules that are available on all fields such as `eq`, `isNull`, etc.

```java
# The user last name is not null
DOOV.when(userLastName.isNotNull()).validate();
```

#### `BooleanCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/BooleanCondition.html))

Rules that are available on `Boolean` fields such as `isTrue`, `isFalse`, etc.

```java
# The account accept emails
DOOV.when(accountAcceptEmail.isTrue()).validate();
```

#### `NumericCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/NumericConditoin.html))

Rules that are available on `Integer`, `Double`, etc. fields such as
`greaterThan`, `lesserThan`, etc.

```java
# The user ID is greater than 0
DOOV.when(userId.greaterThan(0)).validate();
```

#### `IterableCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/IterableCondition.html))

Rules that are avaible on `Collection` fields such as `contains`, etc.

```java
# The account preferences mail list contains 3 elements
DOOV.when(accountPreferencesMail.hasSize(3)).validate();
```

#### `TemporalCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TemporalCondition.html))

Rules that are available on `LocalDate`, `LocalTime` fields such as `after`,
`before`, etc.

```java
# The account creation date is less than 6 months ago
DOOV.when(accountCreationDate.monthsBetween(LocalDateSuppliers.today()).lesserThan(6)).validate();
```

#### `StringCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/StringCondition.html))

Rules that are avaible on `String` fields such as `matches`, `length`, etc.

```java
# The account email mathches email ending in .com
DOOV.when(accountEmail.matches("\\w+@\\w+[.]com")).validate();
```

### Logical rules

Rules that makes composing rules possible.

#### `LogicalBinaryCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)):

#### `LogicalNaryCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)):

TODO

#### `LogicalUnaryCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)):

TODO


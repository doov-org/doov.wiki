## Usage

For a given field of type `DefaultFieldInfo`, it will delegate the
corresponding condition of type `DefaultCondition`. For example, when you call
`DefaultFieldInfo#isNull`, it delegate the rest of the DSL to
`DefaultCondition#isNull`.

## API

### Basic rules

#### `DefaultCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/DefaultCondition.html))

Rules that are available on all fields such as `eq`, `isNull`, etc.

```java
// The user last name is not null
DOOV.when(userLastName.isNotNull()).validate();
```

#### `BooleanCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/BooleanCondition.html))

Rules that are available on `Boolean` fields such as `isTrue`, `isFalse`, etc.

```java
// The account accept emails
DOOV.when(accountAcceptEmail.isTrue()).validate();
```

#### `NumericCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/NumericConditoin.html))

Rules that are available on `Integer`, `Double`, etc. fields such as
`greaterThan`, `lesserThan`, etc.

```java
// The user ID is greater than 0
DOOV.when(userId.greaterThan(0)).validate();
```

#### `IterableCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/IterableCondition.html))

Rules that are avaible on `Collection` fields such as `contains`, etc.

```java
// The account preferences mail list contains 3 elements
DOOV.when(accountPreferencesMail.hasSize(3)).validate();
```

#### `TemporalCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/TemporalCondition.html))

Rules that are available on `LocalDate`, `LocalTime` fields such as `after`,
`before`, etc.

```java
// The account creation date is less than 6 months ago
DOOV.when(accountCreationDate.monthsBetween(LocalDateSuppliers.today()).lesserThan(6)).validate();
```

#### `StringCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/StringCondition.html))

Rules that are avaible on `String` fields such as `matches`, `length`, etc.

```java
// The account email mathches email ending in .com
DOOV.when(accountEmail.matches("\\w+@\\w+[.]com")).validate();
```

### Logical rules

Rules that makes composing rules possible.

#### `LogicalBinaryCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/LogicalBinaryCondition.html)):

Rules that are available on any `Condition` such as `and`, `or`, etc. The order
of declaration is important: the logical rules will get executed from left to
right. There is no logical operator precedence in dOOv!

```java
// The user name is complete
DOOV.when(userFirstName.isNotNull()
      .or(userLastName.isNotNull())
    .validate();
```

#### `LogicalNaryCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/DOOV.html)):
Rules that are applicable to a list of `Condition` such as `count`, `matchAll`,
etc. They are available on the `DOOV` class.

You can use this syntax as you would use logical binary condition, since
`matchAll` is like `and` (and `matchAny` is like `or`), but takes a list of
conditions instead of two elements. It also makes possible to do logical
precedence, by giving you the control over the resulting syntax tree.

```java
// The account is valid either if both first name AND last name is not
// null, OR the email is not null
DOOV.when(DOOV.matchAny(DOOV.matchAll(userFirstName.isNotNull(),
                                      userLastName.isNotNull()),
                        accountEmail.isNotNull()))
    .validate();
```

#### `LogicalUnaryCondition` ([javadoc](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/LogicalUnaryCondition.html)):

Rules that are applicable to one `Condition` such as `negate`, etc. Note that
some are already available on `DefaultCondition`. They are available on the
`DOOV` class.

```java
// Bob cannot have an account
DOOV.when(DOOV.negate(userFirstName.eq("bob"))).validate();
```


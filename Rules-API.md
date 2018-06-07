## Usage

For a given field of type `DefaultFieldInfo`, it will delegate the
corresponding condition of type `DefaultCondition`. For example, when you call
`DefaultFieldInfo#isNull`, it delegate the rest of the DSL to
`DefaultCondition#isNull`.

## API

### Basic rules

- `DefaultCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/DefaultCondition.html)): rules that are available on all fields such as `eq`, `isNull`, etc.
- `BooleanCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/BooleanCondition.html)): rules that are available on `Boolean` fields such as `isTrue`, `isFalse`, etc.
- `NumericCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/NumericConditoin.html)): rules that are available on `Integer`, `Double`, etc. fields such as `greaterThan`, `lesserThan`, etc.
- `IterableCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/IterableCondition.html)): rules that are avaible on `Collection` fields such as `contains`, etc.
- `TemporalCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TemporalCondition.html)): rules that are available on `LocalDate`, `LocalTime` fields such as `after`, `before`, etc.
- `StringCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/StringCondition.html)): rules that are avaible on `String` fields such as `matches`, `length`, etc.

### Logical rules

- `LogicalBinaryCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)): TODO
- `LogicalNaryCondition` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)): TODO
- `LogicalUnaryConditoin` ([javadoc](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/TODO.html)): TODO

## Example

The field `accountAcceptEmail` is of type `BooleanFieldInfo` that delegates the
validation to `BooleanCondition`.

```java
package io.doov.sample.validation;

import static io.doov.sample.field.dsl.DslSampleModel.accountEmailAccepted;

public interface SampleRules {

    // Validates email is accepted
    ValidationRule RULE_EMAIL_ACCEPTED = DslModel
        .when(accountEmailAccepted.isTrue())
        .validate();

}
```


## Documentation

See javadoc for [BooleanCondition](http://doov.io/site/core/apidocs/io/doov/core/dsl/impl/BooleanCondition.html).

## Usage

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


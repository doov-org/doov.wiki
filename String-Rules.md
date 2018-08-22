## Documentation

See javadoc for [StringCondition](https://doov-io.github.io/doov/site/core/apidocs/io/doov/core/dsl/impl/StringCondition.html).

## Usage

The field `accountEmail` is of type `StringFieldInfo` that delegates the
validation to `StringCondition`.

```java
package io.doov.sample.validation;

import static io.doov.sample.field.dsl.DslSampleModel.accountAccepted;

public interface SampleRules {

    // Validates email is accepted
    ValidationRule RULE_EMAIL = DslModel
        .when(accountEmail.matches("\\w+[@]\\w+\\.com"))
        .validate();

}
```


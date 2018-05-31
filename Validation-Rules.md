## Installation

See [latest version in maven central](TODO).

```xml
<!-- The dependency for doov -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-code</artifactId>
  <version>LATEST</version>
</dependency>
<!-- The dependency on your generated DSL -->
<dependency>
  <groupId>com.example</groupId>
  <artifactId>my-generated-dsl</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

## Usage

As the entry point you can either use `io.doov.dsl.DOOV` which is generic and
do not depend on the type of your model, or the generated class
`io.doov.sample.field.dsl.DslModel`.


```java
package com.example.domain.validation;

public class Validation {

    // Generic way of writing a rule
    ValidationRule emailGeneric = DOOV
        .when(accountEmail().matches("..."))
        .validate();

    // Typed way of writing a rule (makes execution more streamlined)
    ModelStepWhen email = DslModel
        .when(accountEmail().matches("..."))
        .validate();

}
```

## API

TODO

## Next

See [[Validation-Engine.md]]


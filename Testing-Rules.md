## Installation

See [latest version in maven central](TODO).

```xml
<!-- The dependency for doov-assertions -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-assertions</artifactId>
  <version>LATEST</version>
</dependency>
<!-- The dependency on your generated DSL -->
<dependency>
  <groupId>com.example</groupId>
  <artifactId>my-generated-dsl</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
<!-- The dependency on your validation rules -->
<dependency>
  <groupId>com.example</groupId>
  <artifactId>my-validation-rules</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

### Usage

The dOOv assertions depends on AssertJ, so you can use the `assertThat` syntax.

```java
ValidationRule rule = DOOV.when(userFirstName().isNotNull().or(userLastName().isNull()))
                          .validate();
assertThat(rule).validates(model).hasFailedNodeEmpty();
```


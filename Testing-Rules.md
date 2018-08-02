## Installation

See [latest version in maven central](https://search.maven.org/#search|ga|1|io.doov).

**Maven**

```xml
<!-- The dependency for doov-assertions -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-assertions</artifactId>
  <version>LATEST</version>
</dependency>
<!-- The dependency on your generated DSL -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-sample-generated</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

**Gradle**

```groovy
dependencies {
  compile group: 'io.doov', name: 'doov-assertions', version: '2.+'
  compile project(':doov-sample-generated')
}
```

## Sample project

This documentation is based on [the sample project in
dOOv](https://github.com/lesfurets/dOOv/tree/master/sample). You can replace
the package name `io.doov.sample` by your package name as `com.example.myapp`
and classes name `Sample` with `MyApp`.

### Usage

The dOOv assertions depends on AssertJ, so you can use the `assertThat` syntax with fluent test assertions.

```java
package io.doov.sample.validation;

import static io.doov.assertions.Assertions.assertThat;
import static io.doov.sample.validation.SampleRules.RULE_EMAIL;

public interface SampleRulesTest {

    private Model model;
    private ModelWrapper modelWrapper;

    @Before
    public void before() {
        Account account = new Account();
        account.setEmail("account@email.com");

        model = new Model();
        model.setAccount(account);
        modelWrapper = new ModelWrapper(model);
    }

    @Test
    public void test() {
        assertThat(RULE_EMAIL).validates(modelWrapper)
                .hasFailureCause("")
                .isFalse();
    }

}
```

## Next

Finished :-)


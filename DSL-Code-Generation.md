## Installation

See [latest version in maven central](TODO).

```xml
<!-- The dependency for the code generator -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-generator</artifactId>
  <version>LATEST</version>
</dependency>
<!-- The dependency on your model -->
<dependency>
  <groupId>com.example</groupId>
  <artifactId>my-domain</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

## Usage

Based on previous section [[Domain-Model-Annotation.md]], we now have an
annotated class named `com.example.domain.model.Model` with an `EMAIL` field ID
from `com.example.domain.field.ModelFieldId`.

The code generator will produce a specific DSL for your domain model.

### Maven code generator

```xml
  <plugin>
    <groupId>io.doov</groupId>
    <artifactId>doov-generator</artifactId>
    <executions>
      <execution>
        <id>doov-generate-model</id>
        <goals>
          <goal>generate</goal>
        </goals>
        <configuration>
          <packageFilter>com.example.model</packageFilter>
          <fieldClass>com.example.domain.field.ModelFieldId</fieldClass>
          <sourceClass>com.example.domain.model.Model</sourceClass>
        </configuration>
      </execution>
    </executions>
  </plugin>
  
  <plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
      <generatedSourcesDirectory>src/generated/java</generatedSourcesDirectory>
    </configuration>
  </plugin>

  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-clean-plugin</artifactId>
    <configuration>
      <filesets>
        <fileset>
          <directory>${basedir}/src/generated</directory>
        </fileset>
      </filesets>
    </configuration>
  </plugin>

```

Then execute install on the project.

```bash
mvn clean install
```

The resulting classes will be in `src/generated/java`

### Gradle code generator

TODO

### Resulting classes

You have generated:

- **`io.doov.sample.field.dsl.DslModel`**: your new DSL for your model :), that
  is the class you are going to use to write validation rules
- **`io.doov.sample.field.ModelFieldInfo`**: internal class for field
  informations
- **`io.doov.sample.model.SampleModelWrapper`**: internal class for the field
  accessors

## Next

See [[Validation-Rules.md]]


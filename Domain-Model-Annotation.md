## Installation

See [latest version in maven central](TODO).

```xml
<!-- The dependency for the annotations, field ID, constraints -->
<dependency>
  <groupId>io.doov</groupId>
  <artifactId>doov-core</artifactId>
  <version>LATEST</version>
</dependency>
```

## Usage

The idea behind dOOv is that you "key" (annotate with an ID) each field you
will want to query later. Those keys are used as a base for the code generator
that will produce the DSL.

### Path constraint, path annotation and field ID

You first need to create a path annotation, a field ID, a readable and a path
constraint:

- **path annotation** make possible the annotation of a field in your model, it
  contains the field ID, the readable of the field, and the path constraint
  (optionnal).
- **field ID** is the ID of the field, it needs to be unique in the model class
  (not in the whole model).
- **readable (optionnal)** is the human-readable form of the field, is it used
  in code generation and in the generated abstract syntax tree (if not provided
  the ID is used).
- **path constraint (optionnal)** limits the possible paths to a field from the
  root of your model, this helps the code generator understand a complex model
  (if not provided the code generator might stop in ambiguous cases).

#### Path annotation

```java
package com.example.domain.field;

@Path
@Retention(RetentionPolicy.RUNTIME)
public @interface ModelPath {

    ModelFieldId field();

    ModelConstraint constraint() default ModelConstraint.NONE;

    String readable() default "";

}
```

#### Field ID

```java
package com.example.domain.field;

public enum ModelFieldId implements FieldId { EMAIL }
```

#### Path constraint

```java
package com.example.domain.field;

public enum ModelConstraint implements PathConstraint { NONE }
```

### Model annotation

You can then annotate your model with the annotation `ModelPath` and the field
ID `EMAIL` you created.

#### Root model class

You need a root model class that will be used as a starting point for the code
generator. It is a common pattern to have multiple root class, with multiple
code generation, that will generate multiple DSLs.

```java
package com.example.domain.model;

public class Model {
    
    private Acccount account;
    
    public Acccount getAcccount() {
        return account;
    }

    public void setAcccount(Acccount account) {
        this.account = account;
    }
    
}
```

#### Account model class

```java
package com.example.domain.model;

public class Account {

    @ModelPath(field = ModelFieldId.EMAIL, readable = "account email")
    private String email;

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

}
```

## Next

See [[DSL-Code-Generation.md]].


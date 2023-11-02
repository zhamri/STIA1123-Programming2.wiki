## A summary of the accessibility for each modifier

| Modifier        | Class | Package | Subclass | World |
|-----------------|:-----:|:-------:|:--------:|:-----:|
| `public`        | Yes   | Yes     | Yes      | Yes   |
| `protected`     | Yes   | Yes     | Yes      | No    |
| *no modifier*   | Yes   | Yes     | No       | No    |
| `private`       | Yes   | No      | No       | No    |

There are __FOUR (4)__ access level modifiers. Each of these modifiers provides a different level of access control and can be applied to: 
1. classes
2. methods
3. constructors
4. variables. 

Here's a list of the modifiers with their accessibility:

1. __Default (no modifier)__: If no access modifier is specified for a class member, Java uses the default access level. Members with default access can be accessed by other members in the same package, but not from outside the package.

2. __Public__: Members marked as public can be accessed from any other class in the Java program, regardless of the package the class is in.

3. __Protected__: Members with protected access can be accessed by classes in the same package and by subclasses even if they are in different packages.

4. __Private__: Members with private access can be accessed only within their own class.


## Example for 'Default' Modifier
```java
class DefaultClass {
    void defaultMethod() {
        // Can be accessed from any other class
    }
}
```

## Example for 'Public' Modifier
```java
public class PublicClass {
    public void publicMethod() {
        // Can be accessed from any other class
    }
}
```

## Example for 'Private' Modifier
```java
public class PrivateExample {
    private int privateVariable = 10;

    private void privateMethod() {
        // Can only be accessed within PrivateExample class
    }
}

```

## Example for 'Protected' Modifier
```java
public class ProtectedExample {
    protected int protectedVariable = 20;

    protected void protectedMethod() {
        // Can be accessed within the same package 
        // and in subclasses even if they are in different packages
    }
}

```
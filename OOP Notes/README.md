[← Back to the Java repository](https://github.com/mananvernekar07/Java)

# Object-Oriented Programming (OOP) in Java

My handwritten OOP notes, with a typed summary for quick revision.

📄 **[Read the handwritten notes (PDF)](OOP_Notes.pdf)**

## Topics
- Classes and objects
- The `this` keyword
- Constructors
- Polymorphism
- Inheritance
- Encapsulation, packages and access modifiers
- Abstraction and interfaces
- The `static` keyword

## Classes and Objects
A **class** is a blueprint for creating objects. An **object** is an instance of a class, with its own properties and behaviour.

```java
class Pen {
    String color;
    String type;
}

public class OOP {
    public static void main(String[] args) {
        Pen pen1 = new Pen();   // creates an object and calls the constructor
        pen1.color = "blue";
        System.out.println(pen1.color);
    }
}
```

`this` refers to the current object, i.e. the one whose method or constructor is running.

## Constructors
- Same name as the class.
- No return type, not even `void`.
- Called once for each object, when it is created.
- Java provides a default no-argument constructor only if you don't write any constructor.

```java
class Student {
    String name;
    int age;

    Student() {}                      // non-parameterized

    Student(String name, int age) {   // parameterized
        this.name = name;
        this.age = age;
    }

    Student(Student other) {          // copy constructor (written by you)
        this.name = other.name;
        this.age = other.age;
    }
}
```

## Four Pillars of OOP
Abstraction, Encapsulation, Inheritance and Polymorphism.

### Polymorphism
The same method name with different behaviour.

| Type | Achieved by | Decided at |
|---|---|---|
| Compile-time | Method overloading | Compilation |
| Run-time | Method overriding | Execution |

Overloaded methods must differ in the number, type or order of parameters. Changing only the return type is not enough.

### Inheritance
A child class acquires the accessible fields and methods of a parent class.

```java
class Shape {}
class Triangle extends Shape {}
```

| Type | Structure |
|---|---|
| Single | A → B |
| Multilevel | A → B → C |
| Hierarchical | A → B and A → C |
| Hybrid | A mix of the above |

Java doesn't allow a class to extend more than one class.

### Encapsulation
Wrapping data and the methods that work on it into a single unit (a class). Fields are usually `private`, with **getters** to read them and **setters** to change them.

A **package** groups related classes. Its public classes can be imported into other files.

| Modifier | Same class | Same package | Subclass in another package | Everywhere |
|---|---|---|---|---|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ (through inheritance) | ❌ |
| default | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

### Abstraction
Showing only the essential details and hiding the implementation.

**Abstract classes**
- Cannot be instantiated.
- Can be extended by subclasses.
- Can have abstract and non-abstract methods, and constructors.
- Constructors themselves cannot be `abstract`.

**Interfaces**
- Define what a class must do.
- Used with `implements`.
- A class can implement several interfaces, which gives a form of multiple inheritance.

## The `static` Keyword
- A `static` member belongs to the class and is shared by all its objects.
- Variables, methods, blocks and nested classes can be `static`. Top-level classes cannot.
- It saves memory, since only one copy of a static variable exists per class.

---
✍️ Notes by [Manan Vernekar](https://github.com/mananvernekar07)

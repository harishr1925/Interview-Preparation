# CORE JAVA - INTERVIEW Q&A

Source notes: Advance java 2026, Java Core1, Core java 2026, java notes. Part A keeps your answers with light cleanup; ⚠️ marks a correction.

# 🎯 PRIORITY GUIDE: What to Study First

Every question below carries its colour, so you can spot the priority while reading.

| Colour | What it means | Questions |
|---|---|---|
| 🔴 **1. Learn in depth** | Explain the internals, draw it, write the code, and handle 3 follow-up questions | HashMap 96-103, 183-186; equals/hashCode 97, 98, 190, 203, 209; String and pool 62-66, 156-158; immutable class 191; ConcurrentHashMap 103, 186; JVM memory, class loading and GC 58-60, 178-181, 202; lambda, functional interfaces and streams 43-45, 108-118; exceptions 81-89, 160-164, 215; coding programs 212-214, 218-232 |
| 🟠 **2. Must know perfectly** | Clear 1-2 minute answer with an example | OOP, polymorphism, abstraction and interfaces 26-42, 46-48; static and final 51-57; overloading/overriding 151, 198; diamond problem 154; Collections: concurrent modification 104, Comparable/Comparator 105, 106, 211, comparisons 166-174, ArrayList growth 187; String output and comparison 69, 159; Java 17/21 119, 120; Singleton 138, 199; Integer cache 200, 210; idempotent 139; self-introduction 140; JDK vs JRE vs JVM 141; output questions 233-247 |
| 🟡 **3. Very likely** | Short, correct answer | Constructors 15-17, 149, 150, 153; inner classes 49, 50, 194; memory leak 61; private vs immutable 67, 68; wrappers 70-72; arrays 73-77; exception basics 78-80; collection basics 90-95, 165; generics 107, 197; multithreading 121-135 (deep dive in the Week 3 file); call by value 136; serialization 137, 176; bytecode, JIT, access modifiers, casting 142-145; composition 147, 148; main overload 152; Object class 155; shallow vs deep copy 175; CopyOnWriteArrayList and TreeMap 188, 189; passwords, String keys, nested classes, interface private methods, records 192-196; scenarios 204-208, 216, 217 |
| 🟢 **4. Good to know** | Quick definition is enough | Basics 1-14, 18-25; var 146; enum 177; reference types 182; checked exceptions in lambdas 201 |

Study order this week: 🔴 first, then 🟠. Revise 🟡 and 🟢 on the train.

# PART A: From Your Notes

## 🔹 Java Basics

**1. 🟢 Describe the features of Java.**

👉 Object-oriented, Portable, Platform independent, Robust, Secure, Multithreaded, High performance.

- **Object-oriented:** Java is based on object-oriented programming where the class and methods describe the state and behavior of an object.
- **Portable:** A Java program gets converted into Java bytecode that can be executed on any platform without any dependency.
- **Platform independent:** Java works on the "write once, run anywhere" principle as it supports multiple platforms like Windows, Linux, Mac, etc.
- **Robust:** Java has strong memory management as there are no pointer allocations. It has automatic garbage collection that helps prevent memory leaks.
- **Secure:** no pointers, so code can't access memory addresses directly. The bytecode verifier checks every class before it runs, and programs run inside the JVM, not directly on the OS. Java also has built-in security APIs (encryption, SSL, authentication).
- **Multithreaded:** Java has built-in support for running many tasks at the same time in one program (`Thread`, `ExecutorService`, `CompletableFuture`). Example: a web server handles many user requests at once, each on its own thread.
- **High performance (JIT compiler):** the JVM first interprets bytecode, which is slower than native code. The JIT (Just-In-Time) compiler finds frequently used ("hot") methods and compiles them into native machine code while the program runs, so they run almost as fast as C/C++. That is why Java apps get faster after a short warm-up (see Q143).

🎯 **Interview Line:** Java is object-oriented, platform independent through bytecode and the JVM, robust because of automatic memory management and exception handling, secure because there are no pointers and the bytecode verifier checks code, multithreaded with built-in thread support, and high performing because the JIT compiles frequently used code to native code.

**2. 🟢 What is JDK?**

👉 JDK stands for Java Development Kit.

- Normally if we write any Java code, we use a compiler to compile the code. JDK is used to compile Java code.
- JDK consists of JRE along with the development tools (javac, java, javadoc, jar, debugger) required to write and execute a program.

**3. 🟢 What is JVM?**

👉 JVM stands for Java Virtual Machine.

- To run our Java code, the source code is first converted into bytecode (.class files), and the JVM executes that bytecode.
- If we have 1000 Java files, we need one class which contains `public static void main(String[] args)`; execution starts from that class and goes to the remaining classes.

⚠️ The "1000 files" point describes the entry point, not the JVM itself. The JVM is the engine that loads, verifies and executes bytecode. There is a different JVM for each OS, which is what makes the same bytecode platform independent.

**4. 🟢 How does JVM work?**

👉 ⚠️ Your notes repeated the entry-point point here. A better answer:

1. **Class Loader** loads the .class files (Bootstrap, Platform, Application loaders).
2. **Bytecode Verifier** checks the bytecode is valid and safe.
3. **Execution Engine** runs it: the interpreter executes bytecode line by line, and the **JIT compiler** converts frequently used code into native machine code for speed.
4. **Runtime data areas** hold data while running: Heap, Stack, Metaspace, PC register, Native method stack.
5. **Garbage Collector** frees unused objects from the heap.

🎯 **Interview Line:** javac turns .java into bytecode; the JVM loads, verifies and executes it, using the JIT to compile hot code to native code.

**5. 🟢 What is JRE?**

👉 JRE stands for Java Runtime Environment.

- JRE provides everything to run a Java program.
- JRE contains JVM + essential libraries.
- The JVM runs our Java files along with the inbuilt library files that come from the JRE.

**6. 🟢 What are the types of data types in Java?**

👉 Data types are categorized into 2 types:

- **Primitive data type** (simple and basic data types)
- **Non-primitive data type** (objects, references: String, arrays, classes, interfaces)

| Type | Size | Range / note |
|---|---|---|
| byte | 1 byte (8 bits) | -2^7 to 2^7-1 (-128 to 127) |
| short | 2 bytes (16 bits) | -2^15 to 2^15-1 |
| int | 4 bytes (32 bits) | -2^31 to 2^31-1 |
| long | 8 bytes (64 bits) | -2^63 to 2^63-1 |
| float | 4 bytes (32 bits) | Limited precision |
| double | 8 bytes (64 bits) | More precise; default for decimal literals |
| char | 2 bytes (16 bits) | Supports Unicode, not only ASCII; uses single quotes |
| boolean | JVM-dependent | true / false |

⚠️ Your notes missed `boolean`. Also: a whole-number literal is `int` by default and a decimal literal is `double` by default (that is why `float f = 1.5;` fails and needs `1.5f`).

**7. 🟢 Explain public static void main(String[] args).**

👉

- **public:** we can access it from anywhere, so the JVM can call it.
- **static:** allows the JVM to call the method without creating an object of the class. The JVM doesn't know how to create your class object, so static is mandatory.
- **void:** a keyword used to specify that the method doesn't return anything.
- **main:** the method where execution starts first.
- **String[] args:** command-line arguments.

⚠️ Your notes said "main is where the compiler starts the execution". It is the **JVM** that starts execution at main, not the compiler.

**8. 🟢 Can we use pointers in Java?**

👉 No, we cannot use pointers in Java because Java uses the reference concept to achieve similar functionality.

- For security purposes pointers are not used, as pointers can directly access main memory, which would make it easier for hackers to attack it.

## 🔹 OOPs Concepts

**9. 🟢 What is OOPS?**

👉 OOPS stands for Object Oriented Programming System, in which programs are considered as a collection of objects. Each object is an instance of a class.

- A class can have multiple variables, and when you create one object of it, that represents one entity.

**10. 🟢 Why use OOPS?**

👉

- Solving complex problems easily
- Code can be reused through inheritance, thereby reducing redundancy
- Data and code are bound together by encapsulation
- OOPS allows data hiding; private data is kept confidential
- Problems can be divided into different parts, making them simple to solve
- Polymorphism gives flexibility by allowing entities to have multiple forms

**11. 🟢 What are the core concepts in OOPS?**

👉 Abstraction, Encapsulation, Inheritance and Polymorphism.

**12. 🟢 What is a class?**

👉

- A class is a design, blueprint or template from which objects are created.
- A class is a logical entity.
- A class is declared once.
- A class doesn't allocate memory for its instance data when it is declared.
- We break a big project into small components, and in Java we create those components with the help of classes.

**13. 🟢 What is an object?**

👉

- An object is an instance of a class.
- An object is a physical entity.
- Objects are created many times as per requirement.
- An object allocates memory (in the heap) when it is created.
- Every object has properties (state) and behavior (methods).

**14. 🟢 What are local variables and instance variables?**

👉

- **Local variable** is defined inside a method, constructor or block (including method parameters). It lives on the stack and has no default value.
- **Instance variable** is defined inside a class and outside a method. It lives in the heap with the object and gets a default value.

⚠️ Your notes said local variables are defined "in method's arguments and inside a class". They are defined inside a method, constructor or block, not directly inside the class.

**15. 🟡 What is a constructor? What are its types?**

👉

1. Constructor name should be the same as the class name, and it is similar to a method.
2. It never returns anything (no return type, not even void).
3. Every time you create an object, a constructor is called.

Types:

1. **Default constructor:** has no parameters and provides default values like 0, null, depending on the type.
2. **Parameterized constructor:** has parameters; we can initialize the values using the parameters.

⚠️ Strictly, the **default constructor** is the no-arg constructor the compiler adds only when you write no constructor at all. A no-arg constructor you write yourself is called a **no-arg constructor**. Interviewers sometimes check this.

**16. 🟡 What is the this keyword?**

👉

- `this` refers to the current class instance variables (useful when parameter and field names are the same).
- `this()` invokes another constructor of the current class.
- `this` can be used to return the current class instance.

**17. 🟡 What are this() and super()?**

👉 Both are used to invoke constructors.

- `this()` invokes a constructor of the current class.
- `super()` invokes a constructor of the parent class.

⚠️ Your notes said they invoke the "default" constructor. They call whichever constructor matches the arguments, for example `this(10)` or `super(name)`. Either one must be the **first statement** in a constructor, so you can't use both in the same constructor. If you write neither, the compiler adds `super()` automatically.

**18. 🟢 What is an anonymous object?**

👉 When we create an object but do not assign it to any reference variable, it is called an anonymous object.

- The object is created in heap memory, but since there is no reference, there is nothing on the stack pointing to it.
- We can use an anonymous object only once.
- Purpose: to execute a method immediately; common in method calls, logging, testing and callbacks.

```java
new Calculator().add(2, 3);   // anonymous object
```

**19. 🟢 What is an anonymous class?**

👉 An anonymous class is a class without a name that is created to override methods of a class or interface.

- No class name
- Used for one-time use
- Can override methods

**20. 🟢 What is inheritance?**

👉

- Inheritance means acquiring all the properties and behavior from the parent class.
- Super class / sub class, or base class / derived class.
- Inheritance means reusing code from another class instead of rewriting it.
- The main advantage is code reusability.
- It represents an IS-A relationship and uses the `extends` keyword.

**21. 🟢 What is redundancy?**

👉 When we write the same code again and again, it is called redundancy. Inheritance helps remove it.

**22. 🟢 What is single level inheritance?**

👉 A child class inherits properties and behavior from one super class. This makes code less repetitive.

**23. 🟢 What is multilevel inheritance?**

👉 A child class inherits properties and behavior from a super class which itself is a subclass of another class (A → B → C).

**24. 🟢 Why is multiple inheritance not supported in Java?**

👉 If a class extends 2 classes and both classes have the same method, the compiler cannot decide which method to call. This is called the **diamond problem**.

- To overcome this, Java allows a class to implement **multiple interfaces**.
- ⚠️ Your notes stopped at "to overcome this". Since Java 8, if two interfaces have the same default method, the class must override it and can choose one with `InterfaceA.super.method()`.

**25. 🟢 Explain inheritance with a real-life scenario.**

👉 Inheritance represents an IS-A relationship where a child class acquires properties and behavior from a parent class.

```java
class Vehicle {
    void start() { System.out.println("Vehicle starts"); }
}
class Car extends Vehicle {
    void music() { System.out.println("Car plays music"); }
}
```

- Car inherits `start()` from Vehicle and has its own feature `music()`. A Car **is a** Vehicle.

```java
class Employee { double salary; }
class Manager extends Employee { double bonus; }
```

- Manager gets salary and also has bonus.

**26. 🟠 What is polymorphism?**

👉 Poly means many and morphism means forms: **one name, many forms**.

- It allows the same method to behave differently based on the object that calls it.
- When an object behaves differently in different situations, it is called polymorphism.
- It is achieved through method overloading and method overriding.

**27. 🟠 What are the types of polymorphism?**

👉

| Compile-time polymorphism | Run-time polymorphism |
|---|---|
| Also called early binding / static binding | Also called late binding / dynamic binding |
| Behavior decided at compile time | Behavior decided at run time |
| Achieved by **method overloading** | Achieved by **method overriding** (dynamic method dispatch) |

**28. 🟠 What is dynamic method dispatch?**

👉 Dynamic method dispatch is the process where the JVM decides which overridden method to call at runtime.

- It happens when method overriding is used.
- The method call depends on the **object**, not on the reference type.
- We call the overridden method using a parent class reference.
- It is also called runtime polymorphism.

```java
Animal a = new Dog();
a.sound();   // Dog's sound() runs, decided at runtime
```

**29. 🟠 What is method overloading?**

👉 Method overloading allows a class to have multiple methods with the same name but different parameters:

- The number of parameters can be different
- The data types of the parameters can be different
- The order of the parameters can be different
- The compiler decides which method to call based on the arguments provided.

**30. 🟠 Can we have different return types in method overloading?**

👉 The return type alone has no effect on overloading. The same method signature with a different return type is not overloading.

- Example: `int sum()` and `float sum()` give a compile-time error.
- If the parameters are different, the return types can also be different.

**31. 🟠 What is method overriding?**

👉 If a subclass has a method with the same name and the same parameters as a method already declared in the parent class, it is called method overriding.

- Same name, same signature, different implementation.
- It needs an IS-A relationship (inheritance).

⚠️ Add the rules interviewers ask for:

- Return type must be the same or a subtype (covariant return type).
- Access modifier can't be more restrictive (a public method can't become private).
- Can't throw new or broader **checked** exceptions.
- `final`, `static` and `private` methods can't be overridden.
- Use `@Override` so the compiler catches mistakes.

**32. 🟠 Can you override private or static methods?**

👉

- Private methods are not accessible outside their own class, so they cannot be overridden.
- Static methods cannot be overridden either, but they can be **hidden** in subclasses (method hiding). Which one runs depends on the reference type, not the object.

**33. 🟠 What is upcasting and downcasting?**

👉

- **Upcasting** means assigning a child class object to a parent class reference. It is automatic and safe.
- **Downcasting** means converting a parent class reference back to a child class reference. It is not automatic and needs explicit casting.

```java
Animal a = new Dog();     // upcasting
Dog d = (Dog) a;          // downcasting
```

⚠️ Your notes had an older definition where both lines said "reference of super class and implementation of sub class". That describes upcasting only; use the definitions above. A wrong downcast throws `ClassCastException`, so check with `instanceof` first.

**34. 🟠 What is static binding vs dynamic binding?**

👉

- Static binding happens at compile time. Used for static, private and final methods (and overloading).
- Dynamic binding happens at runtime. Used for overridden methods.

```java
Animal a = new Dog();  // runtime binding
a.sound();
```

**35. 🟠 What is encapsulation?**

👉 Encapsulation is the process of wrapping data (variables) and the methods that operate on that data into a single unit (class) and restricting direct access to the data.

- We restrict direct access to variables using the `private` access modifier.
- We expose controlled access using getters and setters.

🎯 **Interview Line:** Encapsulation is data hiding plus controlled access: private fields, public methods.

**36. 🟠 What is abstraction?**

👉 Abstraction is the process of hiding the implementation details and showing only the functionality to the user.

- Achieved using abstract classes and interfaces.
- Example: you call `list.add()` without knowing how ArrayList stores the element.

**37. 🟠 What is the abstract keyword / abstract class?**

👉

- A class declared with the `abstract` keyword is called an abstract class.
- An abstract class can have both normal methods and abstract methods.

```java
abstract class Computer {
    public abstract void show();
}
```

**38. 🟠 What is an abstract method? What are its rules?**

👉 Instead of defining a method with a body `{ }`, we only declare it.

Rules:

1. An abstract method can only be in an abstract class (or interface).
2. We cannot create an object of an abstract class, but we can use it as a reference type.
3. An abstract class can have both normal and abstract methods.
4. A subclass must implement all abstract methods, otherwise it must also be abstract.

**39. 🟠 What is an interface?**

👉

1. It is not a class. By default all methods in an interface are public abstract.
2. You can't create an object of an interface.
3. A class must implement all the abstract methods, otherwise it becomes an abstract class.
4. By default all variables in an interface are public static final.
5. Interfaces are used to achieve abstraction; they define a class's behavior.
6. Java doesn't support multiple inheritance of classes, but a class can implement multiple interfaces.

⚠️ "All methods are public abstract" was true only up to Java 7. Since Java 8 interfaces can have **default** and **static** methods, and since Java 9 **private** methods.

**40. 🟠 Why do we use interfaces in Java?**

👉

- **Abstraction:** hiding implementation details and showing functionality to the user. An interface specifies what a class must do.
- **Multiple inheritance:** a class can implement multiple interfaces, while it can only extend one class.
- **Loose coupling:** code depends on the interface, so implementations can change (this is how Spring injects beans).

**41. 🟠 What are the types of interface?**

👉

1. Normal interface
2. Functional interface
3. Marker interface

**42. 🟠 What is a normal interface?**

👉 A normal interface can have abstract methods, default methods, static methods and constants.

**43. 🔴 What is a functional interface?**

👉

1. Also called a Single Abstract Method (SAM) interface.
2. It contains only one abstract method (it can still have default and static methods).
3. We can implement it with a lambda expression.
4. The `@FunctionalInterface` annotation makes the compiler check there is only one abstract method; with more than one, it reports an error. The annotation is not mandatory.

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
Calculator c = (a, b) -> a + b;
System.out.println(c.add(5, 3)); // 8
```

**44. 🔴 What are the common built-in functional interfaces?**

👉 (Your note said to look these up; here they are.)

| Interface | Method | Takes | Returns | Use |
|---|---|---|---|---|
| Runnable | run() | nothing | nothing | Task for a thread |
| Callable<V> | call() | nothing | V (can throw exception) | Task that returns a result |
| Predicate<T> | test(T) | T | boolean | Conditions, `filter()` |
| Function<T,R> | apply(T) | T | R | Transform, `map()` |
| Consumer<T> | accept(T) | T | nothing | `forEach()` |
| Supplier<T> | get() | nothing | T | Create values, `orElseGet()` |
| BiFunction<T,U,R> | apply(T,U) | T, U | R | Two inputs |
| UnaryOperator<T> | apply(T) | T | T | Same type in and out |

```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<String, Integer> length = s -> s.length();
Consumer<String> print = s -> System.out.println(s);
Supplier<Double> random = () -> Math.random();
```

**45. 🔴 What is a custom functional interface?**

👉 A custom functional interface is a user-defined interface that contains exactly one abstract method. It is used for lambda expressions, method references and functional programming.

```java
@FunctionalInterface
interface MyFunctionalInterface {
    void sayHello();
}
MyFunctionalInterface obj = () -> System.out.println("Hello Harish!");
obj.sayHello();
```

**46. 🟠 What is a marker interface?**

👉

1. A marker interface has no methods and no constants. It is also called a tag interface.
2. It marks a class so that the JVM or a framework can apply special behavior.

Examples: `Serializable`, `Cloneable`, `RandomAccess`.

```java
interface MyMarker { }
class Test implements MyMarker { }

if (obj instanceof MyMarker) {
    // special behavior
}
```

- Today, annotations are often used instead of marker interfaces.

**47. 🟠 What is the difference between an abstract class and an interface?**

👉

| Abstract class | Interface |
|---|---|
| Can have abstract and non-abstract methods | Only abstract methods up to Java 7; default and static since Java 8; private since Java 9 |
| Doesn't support multiple inheritance | Supports multiple inheritance |
| Can have final, non-final, static and non-static variables | Only public static final variables (constants) |
| Can provide the implementation of an interface | Can't provide the implementation of an abstract class |
| Declared with `abstract` | Declared with `interface` |
| Can extend one class and implement many interfaces | Can extend other interfaces only |
| Extended using `extends` | Implemented using `implements` |
| Members can be private, protected, etc. | Members are public by default |
| Can have constructors | Can't have constructors |

🎯 **Interview Line:** Use an abstract class to share state and code among related classes; use an interface to define a contract that unrelated classes can implement.

**48. 🟠 What is the difference between a class and an interface?**

👉

- A class can have implementation; an interface defines a contract.
- A class supports single inheritance; an interface supports multiple implementation.
- We can create objects of a class, not of an interface.

**49. 🟡 What is an inner class?**

👉

1. A class inside a class is called an inner class.
2. You can't create an object of a (non-static) inner class directly, because the inner class belongs to an outer class object.

Why use an inner class?

1. It can access private members of the outer class.
2. It helps in better code organization.

```java
class Outer {
    class Inner {
        void show() { System.out.println("This is inner class"); }
    }
}
Outer obj = new Outer();               // outer class object
Outer.Inner obj1 = obj.new Inner();    // inner class object
```

⚠️ A **static nested class** is different: it doesn't need an outer object (`new Outer.Nested()`).

**50. 🟡 What is an anonymous inner class?**

👉

1. An anonymous inner class is a class without a name that is declared and instantiated at the same time.
2. It is used when you need a one-time implementation of a class or interface.
3. Mostly used with interfaces and abstract classes.

```java
Runnable r = new Runnable() {
    @Override
    public void run() { System.out.println("Running"); }
};
```

- Since Java 8, a lambda replaces this for functional interfaces: `Runnable r = () -> System.out.println("Running");`

**51. 🟠 What is the final keyword?**

👉 `final` is used to declare a variable, method or class as something that cannot be changed.

- **final variable:** value can't be changed once assigned. `final int id = 10;`
- **final method:** no one can override it. `public final void show()`
- **final class:** can't be extended, which stops inheritance. `final class A` (example: String)

**52. 🟠 What is the difference between final, finally and finalize?**

👉

- **final:** keyword for constant variables, non-overridable methods and non-inheritable classes.
- **finally:** block used in exception handling; it runs whether an exception occurs or not.
- **finalize():** method called by the GC before an object is collected. It is deprecated (Java 9) and should not be used.

## 🔹 static Keyword

**53. 🟠 What is the static keyword?**

👉 The static keyword means you are making something a **class member**, not an object member. It is mainly used for memory management. It can be applied to variables, methods, blocks and nested classes.

**54. 🟠 What is a static variable?**

👉

- Static variables are shared by all objects; only one copy exists.
- Changing the value of a static variable affects all objects.
- Static variables are accessed using the class name, not the object.
- Static variables can be used inside both static and non-static methods.

**55. 🟠 What is a static method?**

👉

- To access a non-static method, we first need to create an object of the class. A static method can be called directly with the class name.
- A static method can use static variables but cannot directly use instance variables (or `this`).
- Example: `main` is static because it must be accessible before any object is created.

**56. 🟠 What is a static block?**

👉 A static block is a set of instructions that runs only once, when the class is loaded into memory. It is also called a static initialization block. It is used to initialize static variables.

```java
static {
    System.out.println("Runs once when the class loads");
}
```

**57. 🟠 What is the difference between a static block and an instance block?**

👉

- A static block executes only once, when the class is loaded, to initialize static variables or call a static method.
- An instance block executes every time an object is created (before the constructor body) to initialize instance variables.

## 🔹 Memory, String and Wrapper Classes

**58. 🔴 What is inside JVM memory (stack and heap)?**

👉 When we create and store variables, JVM memory is mainly divided into 2 parts:

**Stack**

- Follows Last In First Out (LIFO).
- Every method call gets its own stack frame.
- It stores local variables: the value for primitives, or the address of the object in the heap.
- Each thread has its own stack.

**Heap**

- Heap memory has no fixed size and can grow.
- All objects and their instance variables are stored in the heap.
- It is shared by all threads and cleaned by the garbage collector.

⚠️ Your notes said the heap "stores the definitions of methods". Since Java 8, class metadata and method code live in **Metaspace** (outside the heap), not in the heap. The "key and value columns" picture of the stack is a simplification.

**59. 🔴 What is the purpose of garbage collection?**

👉

- Garbage collection identifies and discards objects that are no longer needed (no references) so their memory can be reclaimed and reused.
- GC is Java's automatic memory management.

**60. 🔴 What is garbage collection and what are its types?**

👉

- GC removes unused objects from the heap.
- It runs automatically in the background.
- It improves memory efficiency.
- Types: Serial, Parallel, G1 (default since Java 9), ZGC (low pause), and Shenandoah.

**61. 🟡 How do you prevent a memory leak?**

👉

- Remove unused object references.
- Close DB and IO resources properly (use try-with-resources).
- Avoid too many static objects and ever-growing static collections or caches.
- Use weak references when needed.
- Remove listeners and clear `ThreadLocal` values after use.

**62. 🔴 What is a String?**

👉 A String is a sequence of characters that can contain letters, numbers, symbols and spaces, enclosed within double quotes.

- Strings are immutable by default.
- To make it mutable, Java has 2 special classes: StringBuffer and StringBuilder.
- Types of strings: mutable (StringBuffer, StringBuilder) and immutable (String).

**63. 🔴 What is the String Constant Pool?**

👉

- A special memory area inside the heap.
- Stores string literals.
- Avoids duplicate string objects.
- Improves memory efficiency.
- When we create a string literal, the JVM first checks whether the value already exists in the pool. If not, it creates a new object.

```java
String a = "Hello";
String b = "Hello";              // same reference as a
String c = new String("Hello");  // new object in heap, outside the pool
System.out.println(a == b);      // true
System.out.println(a == c);      // false
```

⚠️ Your notes said "whenever we create a string" it goes to the pool, and that strings are immutable "since it is constant". Only **literals** go to the pool automatically; `new String()` creates a separate heap object. Immutability is a design choice that makes the pool safe, not a result of the pool (see Q156).

**64. 🔴 What is StringBuffer?**

👉 StringBuffer is a class that represents a mutable sequence of characters, allowing you to modify the content without creating a new object every time.

- Thread-safe: its methods are synchronized.
- Slower because of synchronization.
- Used in multi-threaded environments.
- Default capacity is 16 **characters**; it grows as (old capacity × 2) + 2.

⚠️ Your notes said "16 bytes". It is 16 characters.

**65. 🔴 What is StringBuilder?**

👉 StringBuilder can be used when you want to modify a string without creating a new object. For example, it boosts performance when concatenating many strings in a loop.

- Not thread-safe: its methods are not synchronized.
- Faster than StringBuffer.
- Used in single-threaded applications (most cases).

**66. 🔴 What is the difference between == and equals()?**

👉

- `==` compares memory references (addresses).
- `equals()` compares values (content).
- For String, `equals()` checks content.
- Override `equals()` in your own classes to compare values.

```java
String a = new String("test");
String b = new String("test");
System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

**67. 🟡 Is private the same as immutable?**

👉

- No. `private` only controls access; the value can still change through methods.
- Immutable means the object cannot change after creation. Example: String.
- To make a class immutable, use final fields, no setters and a final class (see Q191).

**68. 🟡 Give an example of mutable vs immutable in a movie booking system.**

👉

- Booking details: mutable (seat selection can change).
- User ID: immutable.
- Ticket price at booking time: immutable once confirmed.
- String is immutable by default.

**69. 🟠 What is the output of System.out.println("Test"+100+200) and System.out.println(100+200+"Test")?**

👉 Evaluation goes left to right:

- `"Test"+100+200` → `Test100200` (string concatenation happens first).
- `100+200+"Test"` → `300Test` (addition happens first).

**70. 🟡 What is a wrapper class?**

👉

- Java is not 100% object-oriented because it supports primitive types like int, float, double, char and boolean.
- Collections and many frameworks work only with objects, not primitives.
- To overcome this, Java provides a wrapper class for every primitive: `int` → `Integer`, `char` → `Character`, `double` → `Double`, etc.

**71. 🟡 What is autoboxing and unboxing?**

👉

- **Autoboxing:** converting a primitive type to its object type, like `int` to `Integer`.
- **Unboxing:** converting an object type to its primitive type, like `Integer` to `int`.

```java
Integer x = 10;   // autoboxing
int y = x;        // unboxing
```

**72. 🟡 Why do collections need wrapper classes?**

👉

- Collections store only objects.
- Primitive types are not allowed.
- Wrappers convert primitives to objects. Example: `List<Integer>`, not `List<int>`.

## 🔹 Arrays

**73. 🟡 What is an array?**

👉 An array is a collection of elements of the same type stored in contiguous memory locations, accessed using an index.

- Index starts at 0.
- Since we use the `new` keyword to create an array, it is an object in heap memory.
- Accessing an invalid index throws `ArrayIndexOutOfBoundsException`.

⚠️ Your notes said all elements are 0 by default. The default depends on the type: 0 for numbers, `false` for boolean, `'\u0000'` for char, and `null` for objects.

**74. 🟡 What are the advantages of arrays?**

👉

- **Code optimization:** we can retrieve or sort data efficiently.
- **Random access:** we can get any element directly by its index in O(1).

**75. 🟡 What are the drawbacks of arrays?**

👉

- Once you specify the size, it is fixed and can't be changed.
- Searching or inserting needs traversal, which takes time.
- Only one data type can be stored in an array.
- To overcome these drawbacks, the Collections framework came.

**76. 🟡 What is a multi-dimensional array?**

👉 It stores data in row and column format.

```java
int[][] numbers = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
for (int i = 0; i < numbers.length; i++) {          // rows
    for (int j = 0; j < numbers[i].length; j++) {   // columns
        System.out.print(numbers[i][j] + " ");
    }
    System.out.println();
}
```

**77. 🟡 Write a program to sort an array without using a built-in sort.**

👉

```java
int[] arr = {5, 1, 4, 2, 3};
for (int i = 0; i < arr.length; i++) {
    for (int j = i + 1; j < arr.length; j++) {
        if (arr[i] > arr[j]) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }
}
System.out.println(Arrays.toString(arr)); // [1, 2, 3, 4, 5]
```

- Time complexity is O(n²). In real code use `Arrays.sort()`, which is O(n log n).

## 🔹 Exception Handling

**78. 🟡 What is an exception?**

👉 An exception is an event that occurs during the execution of a program and disrupts the normal flow of instructions.

**79. 🟡 What are the types of errors?**

👉

1. **Compile-time error:** syntax errors in the code that are found easily and fixed before the program runs.
2. **Runtime error:** occurs after compilation, while the program runs. Caused by issues like divide by zero, array index out of bounds, or running out of memory. It is harder to find, and execution stops unless we handle it with try-catch.
3. **Logical error:** the program runs but gives the wrong result.

**80. 🟡 What are try and catch?**

👉

- **try:** a block that contains statements in which an exception can occur.
- **catch:** a block that handles the exception thrown in the try block.

```java
int a = 10, b = 0;
try {
    int result = a / b;
    System.out.println("Result: " + result);
} catch (ArithmeticException e) {
    System.out.println("Error: Cannot divide by zero!");
}
System.out.println("Program continues after try-catch.");
```

**81. 🔴 What is the difference between checked and unchecked exceptions?**

👉

| Checked exception | Unchecked exception |
|---|---|
| Checked at compile time | Occur at runtime; compiler doesn't check them |
| Must be handled with try-catch or declared with throws | Optional to handle |
| Extend `Exception` (not RuntimeException) | Extend `RuntimeException` |
| IOException, SQLException, FileNotFoundException | ArithmeticException, NullPointerException, ArrayIndexOutOfBoundsException |

**82. 🔴 Explain the exception hierarchy.**

👉

```
java.lang.Object
       |
java.lang.Throwable
       |
  -------------------------
  |                       |
Error                 Exception
                          |
             ------------------------------
             |                            |
   Checked exceptions          RuntimeException (unchecked)
```

- **Throwable:** superclass of all errors and exceptions.
- **Error:** serious problems not meant to be caught (OutOfMemoryError, StackOverflowError).
- **Exception:** problems that can be caught and handled.

**83. 🔴 What is the throw keyword?**

👉

- `throw` is used to explicitly throw an exception from a method or block.
- It throws an exception based on a condition, for example when a user enters incorrect data.

```java
public static void checkAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("Age must be 18 or above");
    }
    System.out.println("Age is valid: " + age);
}
```

⚠️ Your example threw `ArithmeticException` for an invalid age. Use `IllegalArgumentException` (or a custom exception) for invalid input; ArithmeticException is for math errors.

**84. 🔴 What is the throws keyword?**

👉

- `throws` is used in a method declaration to declare which exceptions the method might throw.
- It tells the caller that they must handle these exceptions.

```java
public static void readFile() throws IOException {
    FileReader file = new FileReader("test.txt");
    BufferedReader br = new BufferedReader(file);
    System.out.println(br.readLine());
    br.close();
}

public static void main(String[] args) {
    try {
        readFile();
    } catch (IOException e) {
        System.out.println("Exception caught: " + e.getMessage());
    }
}
```

**85. 🔴 What is the difference between throw, throws and Throwable?**

👉

- **throw:** used to explicitly throw one exception object.
- **throws:** declares exceptions in the method signature.
- **Throwable:** the parent class of Exception and Error.

**86. 🔴 Is it mandatory to use try with catch?**

👉 No, not always.

- Mandatory to handle (try-catch or throws) for **checked** exceptions like IOException and FileNotFoundException.
- Not mandatory for **unchecked** exceptions like ArithmeticException and NullPointerException.
- Also, a `try` can be used with only `finally` (`try-finally`) or as try-with-resources, without catch.

**87. 🔴 I have try and finally. How can I make the finally block not execute?**

👉 Normally you can't: finally always executes whether an exception occurs, no exception occurs, or a return statement is used. It is skipped only when:

1. `System.exit()` is called: the JVM shuts down immediately.
2. An infinite loop or blocking call never lets control reach finally.
3. The JVM crashes or the process is killed, or a daemon thread is stopped because the JVM exits.

**88. 🔴 When do we throw an exception in a project?**

👉

- When a business rule fails.
- When invalid input is provided.
- When a resource is not found.
- When custom validation fails.

```java
if (age < 18)
    throw new IllegalArgumentException("Not eligible");
```

**89. 🔴 How do you handle errors in your project?**

👉

- Used try-catch blocks where recovery is possible.
- Created custom exceptions for business errors.
- Used a global exception handler (`@RestControllerAdvice` with `@ExceptionHandler`) to return proper HTTP responses.
- Logged errors properly with enough context.
- For failed transactions, used resubmit and trigger mechanisms to retry them.

## 🔹 Collections and Generics

**90. 🟡 What is the Collection framework?**

👉 The Collection framework provides an architecture to store and manipulate a group of objects.

- It supports searching, sorting, insertion, manipulation and deletion.
- A collection means a single unit of objects.
- Interfaces: List, Set, Queue, Deque. Classes: ArrayList, Vector, LinkedList, PriorityQueue, HashSet, LinkedHashSet, TreeSet.
- It supports dynamic resizing and simplifies data handling.

⚠️ `Map` (HashMap, TreeMap) is part of the Collections framework but does **not** extend the `Collection` interface.

**91. 🟡 What is the difference between Collection and Collections?**

👉

- `Collection` is an interface (root of List, Set, Queue).
- `Collections` is a utility class with static methods like `sort()`, `reverse()`, `synchronizedList()`.

```java
Collections.sort(list);
```

**92. 🟡 What is ArrayList?**

👉

- Resizable array implementation.
- Allows duplicates.
- Maintains insertion order.
- Fast random access by index.

```java
List<String> list = new ArrayList<>();
```

**93. 🟡 How is LinkedList resizable?**

👉

- Uses a doubly linked list.
- No fixed size.
- Nodes are connected by references (previous and next).
- Easy insertion and deletion.

**94. 🟡 What is the difference between Set and HashSet?**

👉

- Set is an interface.
- HashSet is an implementation of Set.
- HashSet doesn't maintain order.
- Duplicate values are not allowed.

**95. 🟡 Give a real-time example of Set.**

👉

- Store unique user emails.
- Prevent duplicate product IDs.
- Store unique roles.

```java
Set<String> emails = new HashSet<>();
emails.add("test@gmail.com");
```

**96. 🔴 What is HashMap?**

👉

- HashMap stores key-value pairs.
- It allows one null key and multiple null values.
- It is not thread-safe.
- It uses hashing internally.
- It doesn't maintain insertion order.

**97. 🔴 How are equals() and hashCode() used in HashMap?**

👉

- `hashCode()` decides the bucket location.
- `equals()` checks equality inside the bucket.
- Both are used together to avoid duplicate keys and to find the right key on `get()`.

**98. 🔴 Why do we override equals() and hashCode()?**

👉

- To compare objects by value instead of memory address.
- Required when objects are used as keys in HashMap or elements in HashSet.
- If `equals()` is overridden, `hashCode()` must also be overridden.
- Ensures proper storage in collections.

**99. 🔴 What is the load factor of HashMap?**

👉

- Default load factor is 0.75.
- It decides when resizing happens.
- When 75% of the capacity is filled, resizing occurs.
- It balances memory and performance.

**100. 🔴 When does HashMap resizing happen?**

👉

- When size > capacity × load factor (16 × 0.75 = 12 by default).
- Default capacity is 16.
- Capacity doubles.
- Entries are redistributed into the new buckets (rehashing).

**101. 🔴 What is a Red-Black Tree in HashMap?**

👉

- A self-balancing binary search tree.
- Used in HashMap (Java 8+) when a bucket has too many entries.
- Improves lookup in that bucket from O(n) to O(log n).
- Maintains balance using color rules.

⚠️ A bucket converts to a tree when it has more than 8 entries **and** the table capacity is at least 64; otherwise HashMap resizes instead. It converts back to a list at 6 entries.

**102. 🔴 What is the output if we put a null key in HashMap?**

👉

- HashMap allows one null key; it is stored in bucket 0.
- Multiple null values are allowed.

```java
map.put(null, "Test");
System.out.println(map);   // {null=Test}
```

**103. 🔴 What is the difference between ConcurrentHashMap and a synchronized HashMap?**

👉

- Both are thread-safe.
- `Collections.synchronizedMap()` locks the whole map for every operation.
- ConcurrentHashMap allows many threads to read and write at the same time, so it performs better.
- ConcurrentHashMap doesn't allow null keys or null values.

⚠️ Your notes said it "locks only a segment". That was Java 7. Since Java 8, it uses CAS operations and locks only the **single bucket** being updated; reads don't lock.

**104. 🟠 What happens if a collection is modified by multiple threads?**

👉 If a collection is modified by multiple threads without synchronization, it can cause data inconsistency or `ConcurrentModificationException`, because most collections are not thread-safe. Use concurrent collections (ConcurrentHashMap, CopyOnWriteArrayList) or synchronization.

**105. 🟠 What is the difference between Comparable and Comparator?**

👉

| Comparable | Comparator |
|---|---|
| Natural (default) sorting | Custom sorting |
| Implemented inside the same class | Separate class or lambda |
| Method `compareTo(T o)` | Method `compare(T o1, T o2)` |
| `java.lang` package | `java.util` package |
| One sort order | Many sort orders |

```java
class Employee implements Comparable<Employee> {
    int salary;
    public int compareTo(Employee e) {
        return Integer.compare(this.salary, e.salary);
    }
}
Comparator<Employee> byName = (e1, e2) -> e1.name.compareTo(e2.name);
```

⚠️ Your example used `this.salary - e.salary`. Subtraction can overflow for large or negative values and give the wrong order; use `Integer.compare()`.

**106. 🟠 Can the same class use Comparable and a separate Comparator?**

👉 Yes, both can be used together: Comparable for default sorting and Comparator for custom sorting. This is very common in real projects.

**107. 🟡 What are generics?**

👉

- Provide type safety at compile time.
- Avoid `ClassCastException` and explicit casting.
- Used heavily in collections.
- Improve code reusability.

```java
List<String> list = new ArrayList<>();
```

## 🔹 Java 8, 17 and 21 Features

**108. 🔴 What are the main features of Java 8?**

👉

- **Lambda expressions:** a short way to implement functional interfaces; removes the need for anonymous classes; commonly used with streams and collections.
- **Functional interfaces:** interfaces with one abstract method (Runnable, Callable, Predicate).
- **Stream API:** process collections in a functional style (filter, map, reduce); can run in parallel.
- **Optional:** a container that may or may not hold a value; helps avoid NullPointerException.
- **Default methods:** methods with a body in an interface; add new methods without breaking existing classes.
- **Date and Time API (java.time):** immutable and thread-safe; easier than old Date and Calendar.
- **Method references:** shorter form of lambdas using `::`.

**109. 🔴 What is a lambda expression?**

👉

- A Java 8 feature that provides a short and simple way to write code.
- It is a short block of code that takes parameters and returns a value.
- It simplifies anonymous inner classes.
- It provides the implementation of a **functional interface**.

```java
@FunctionalInterface
interface Add {
    int sum(int a, int b);
}
Add add = (a, b) -> a + b;
System.out.println(add.sum(10, 20)); // 30
```

⚠️ Your note said "it provides the implementation for lambda expression". It provides the implementation of a functional interface's single abstract method.

**110. 🔴 What is a method reference?**

👉

- A shortcut for a lambda expression that only calls an existing method.
- Uses the `::` operator.
- Makes code more readable.

```java
list.forEach(System.out::println);   // same as x -> System.out.println(x)
```

Types: static method (`Integer::parseInt`), instance method of an object (`System.out::println`), instance method of a type (`String::length`), constructor (`ArrayList::new`).

**111. 🔴 What is Map.Entry::getKey?**

👉

- A method reference used in streams to get the key from a map entry.
- Cleaner than the lambda `e -> e.getKey()`.

```java
map.entrySet()
   .stream()
   .map(Map.Entry::getKey)
   .forEach(System.out::println);
```

**112. 🔴 What is a default method?**

👉

- A method with an implementation inside an interface.
- Helps add new methods without breaking existing implementing classes.
- Implementing classes can use it directly.
- It can be overridden if needed.
- Default methods are inherited; static interface methods are not inherited by implementing classes.

**113. 🔴 What is the Optional class?**

👉

- Used to avoid NullPointerException.
- Introduced in Java 8.
- Represents a value that may or may not be present.
- Provides methods like `isPresent()`, `orElse()`, `orElseGet()`, `orElseThrow()`, `map()`.

```java
Optional<String> name = Optional.ofNullable(null);
System.out.println(name.orElse("Default")); // Default
```

**114. 🔴 What are streams?**

👉

- Introduced in Java 8 (`java.util.stream` package).
- Process collections of objects (List, Set, Map) in a functional style.
- Support filter, map and reduce operations.
- Don't modify the original data; they produce a new result.
- Execution happens only when a terminal operation is called (lazy evaluation).

**115. 🔴 How do streams work?**

👉

1. Create a stream from a collection.
2. Apply intermediate operations like `filter()` and `map()`.
3. Call a terminal operation like `collect()`.
4. The result is stored in a new collection.

```java
List<String> names = users.stream()
    .filter(u -> u.isActive())
    .map(User::getName)
    .collect(Collectors.toList());
```

**116. 🔴 What are terminal operations in streams?**

👉

- A terminal operation produces the final result.
- After it runs, the stream is closed and can't be reused.
- Examples: `collect()`, `forEach()`, `count()`, `reduce()`, `findFirst()`.
- Required to execute the stream pipeline.

```java
list.stream().count();
```

**117. 🔴 Where do you use streams in your project?**

👉

- Filtering active users or records.
- Sorting lists, like employees by salary.
- Grouping orders by category (`Collectors.groupingBy`).
- Removing duplicates (`distinct()`).
- Converting entities to DTOs (`map()`).

**118. 🔴 Give a real-time use of functional interfaces.**

👉

- Used with lambda expressions.
- Common in streams (`filter` takes a Predicate, `map` takes a Function).
- Used in event handling and callbacks.

```java
Predicate<Integer> p = x -> x > 10;
```

**119. 🟠 What are the main features of Java 17 (LTS)?**

👉

**Records**

- A special class used only to carry data (like a DTO).
- Auto-generates constructor, getters, `equals()`, `hashCode()`, `toString()`.
- Fields are private final, so records are immutable (shallowly).
- Used for API responses and data transfer.

```java
public record User(String name, int age) {}
```

**Sealed classes**

- Restrict which classes can extend or implement them.
- Help control inheritance; useful in domain modeling (for example, payment types).
- Permitted subclasses must be `final`, `sealed` or `non-sealed` (records are implicitly final). A sealed interface can also permit interfaces.

```java
public sealed class Payment permits CardPayment, UpiPayment {}
```

**Pattern matching for instanceof**

- Simplifies type checking and casting; reduces boilerplate.

```java
// Before Java 16
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
// Java 17
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

**120. 🟠 What are the main features of Java 21 (latest LTS)?**

👉

- **Virtual threads:** lightweight threads managed by the JVM; handle thousands of concurrent tasks with little memory; useful for high-concurrency microservices. `Thread.startVirtualThread(runnable)`.
- **Pattern matching for switch:** switch can match types and patterns; cleaner than if-else chains for business rules.
- **Record patterns:** extract record components directly in pattern matching; reduces boilerplate in DTO handling.
- Also: sequenced collections (`getFirst()`, `getLast()`, `reversed()`).

```java
String result = switch (obj) {
    case Integer i -> "Integer " + i;
    case String s  -> "String " + s;
    default        -> "Unknown";
};
```

## 🔹 Multithreading (from your notes)

**121. 🟡 What is a thread?**

👉

- A thread is the smallest unit of execution inside a process.
- It is a lightweight subprocess that allows multiple tasks to run concurrently within a single program.
- Threads share resources of the same process (memory, file handles, network connections), so they are more efficient than processes.
- Why use threads: to improve performance, handle multiple tasks at the same time, and keep applications responsive.

**122. 🟡 What is multithreading and how does it work?**

👉 Multithreading means running multiple threads simultaneously within a single program.

- The JVM creates multiple threads.
- The CPU switches between threads quickly (context switching), or runs them in parallel on multiple cores.
- Threads share the same memory space.
- Execution happens concurrently.
- Example: a browser loading content, playing a video and running animations at the same time.

**123. 🟡 What is the difference between a thread and a process?**

👉

| Thread | Process |
|---|---|
| Part of a process | Independent program |
| Shares memory with other threads | Has a separate memory space |
| Lightweight | Heavyweight |
| Faster context switching | Slower context switching |
| Communication is easy (shared memory) | Communication needs IPC |
| A failure can affect the whole process | A failure usually doesn't affect other processes |

👉 Example: a browser is a process; its tabs can be threads.

**124. 🟡 What is IPC?**

👉 IPC (Inter-Process Communication) is a mechanism that lets different processes communicate.

- Processes have separate memory, so they can't share data directly.
- IPC exchanges data safely between them.
- Examples: pipes, sockets, shared memory, message queues.

**125. 🟡 Explain the thread life cycle.**

👉 A thread goes through these states:

- **New:** created but not started.
- **Runnable:** ready to run, waiting for CPU (or running).
- **Blocked:** waiting to acquire a lock.
- **Waiting:** waiting indefinitely for another thread (`wait()`, `join()`).
- **Timed waiting:** waiting for a fixed time (`sleep()`, `wait(ms)`).
- **Terminated:** finished execution.

Controlled using `start()`, `sleep()`, `join()`, `wait()`, `notify()`.

⚠️ Your notes listed "Running" as a separate state. In Java's `Thread.State` enum there is no RUNNING; a running thread is in the RUNNABLE state. Mentioning this impresses interviewers.

**126. 🟡 How does Thread.sleep() work?**

👉 `Thread.sleep()` pauses the current thread for a specified time.

- The thread goes into the TIMED_WAITING state.
- After the time completes, it moves back to RUNNABLE.
- It does **not** release locks: other threads can't enter that synchronized block until the sleeping thread finishes.
- (`wait()`, by contrast, releases the lock.)

**127. 🟡 What is synchronization?**

👉 Synchronization ensures only one thread at a time can access a shared resource (a variable, method or block of code).

- It prevents data inconsistency and race conditions.
- It makes the operation atomic (indivisible) and thread-safe.

**128. 🟡 How do you avoid a collision (race condition)?**

👉

- A collision happens when multiple threads modify shared data at the same time.
- Use `synchronized` to allow one thread at a time.
- Use `Lock` or atomic classes (`AtomicInteger`).
- Use concurrent collections like ConcurrentHashMap.

**129. 🟡 How do you synchronize threads?**

👉

1. **synchronized method:** only one thread at a time executes the method.

```java
public synchronized void increment() { count++; }
```

2. **synchronized block:** locks only a specific part of the code.

```java
public void increment() {
    synchronized (this) { count++; }
}
```

3. **ReentrantLock:** more control: `tryLock()`, fairness, manual unlock.

```java
ReentrantLock lock = new ReentrantLock();
public void increment() {
    lock.lock();
    try { count++; } finally { lock.unlock(); }
}
```

4. **volatile:** visibility only, not atomicity (`count++` is still unsafe).

```java
volatile boolean running = true;
```

5. **Concurrent collections:** thread-safe collections.

```java
ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();
```

**130. 🟡 What is the volatile keyword?**

👉

- volatile ensures visibility of changes to a variable across threads.
- It tells the JVM the variable can be modified by multiple threads, so reads and writes go to main memory instead of a thread's cache.
- It does **not** guarantee atomicity: `count++` on a volatile variable is still not thread-safe. Use `AtomicInteger` or synchronized for that.

**131. 🟡 What is a deadlock?**

👉

- A deadlock happens when two threads each wait for a lock the other holds.
- It creates a circular dependency.
- The threads stay blocked forever.
- Avoid it by always acquiring locks in the same order, using `tryLock()` with a timeout, and keeping synchronized blocks small.

**132. 🟡 What is a thread pool and how does it work internally?**

👉 A thread pool is a collection of pre-created threads that are ready to execute tasks.

- Instead of creating a new thread for every task, threads are reused, which improves performance.
- Tasks are submitted to a queue.
- Worker threads pick tasks from the queue and run them.

```java
ExecutorService service = Executors.newFixedThreadPool(5);
service.submit(() -> System.out.println("Task"));
service.shutdown();
```

**133. 🟡 What is the Java Memory Model (JMM)?**

👉

- The JMM defines how threads interact through memory: when a write by one thread becomes visible to another.
- It defines the **happens-before** rules: for example, unlocking a monitor happens-before the next lock of it, and a volatile write happens-before the next read of that variable.
- It ensures visibility using `volatile` and `synchronized`.
- It avoids inconsistent data in multithreading.

⚠️ Your notes said the JMM "divides memory into heap and stack". That describes JVM memory areas (Q58), not the JMM. The JMM is about visibility and ordering between threads.

**134. 🟡 What is the difference between synchronous and asynchronous calls?**

👉

- A synchronous call waits for the response; it blocks execution.
- An asynchronous call doesn't wait; the caller continues and handles the result later.
- Async improves responsiveness and throughput (the single task doesn't get faster).

**135. 🟡 How do you use synchronous and asynchronous calls in Java?**

👉

- Sync: a normal method call.
- Async: use `CompletableFuture` (or `@Async` in Spring).
- Used for API calls or long-running tasks.

```java
CompletableFuture.runAsync(() -> System.out.println("Async task"));

CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> callApi())
    .thenApply(String::toUpperCase);
```

## 🔹 Other Concepts

**136. 🟡 Is Java call by value or call by reference?**

👉

- Java is **call by value** only.
- For objects, the reference is passed by value (a copy of the address).
- So a method can modify the object's state.
- But it can't change the caller's original reference to point to a new object.

**137. 🟡 What is serialization?**

👉

- Converting an object into a byte stream.
- Used to store or transfer an object (files, network, caching, sessions).
- The class must implement `Serializable`.
- Deserialization converts the byte stream back to an object.

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
}
```

**138. 🟠 What is a Singleton?**

👉

- Singleton ensures only one object of a class is created.
- The constructor is private.
- The object is accessed through a static method.
- Used for logging, configuration or connection managers.

```java
class Singleton {
    private static final Singleton instance = new Singleton();  // eager
    private Singleton() {}
    public static Singleton getInstance() { return instance; }
}
```

⚠️ Your example is the eager, thread-safe version. Interviewers often ask for lazy, thread-safe versions too: double-checked locking with a `volatile` instance, or an `enum` singleton (safest against reflection and serialization). See Q199.

**139. 🟠 What does idempotent mean?**

👉

- The same request gives the same result no matter how many times it is called.
- No duplicate effect.
- Common in REST APIs: GET, PUT and DELETE are idempotent; POST is not.

## 🔹 Self Introduction

**140. 🟠 Describe your experience with Core Java and how it relates to the job.**

👉 ⚠️ Your notes said "two years of experience". Updated for your current profile:

- In my 4+ years as a Java backend developer, I've used Core Java daily as the foundation for building backend services.
- I use OOP and design principles to structure services, collections and streams for data processing, exception handling with custom exceptions and a global handler, and multithreading concepts in queue-based processing.
- In my current project I'm helping split a monolithic telecom platform into separate services, which needs strong Java fundamentals in design, performance and debugging.
- I also fix production defects, which needs a solid understanding of exceptions, memory and concurrency.

# PART B: Extra Questions Expected in Interviews

## 🔹 Java Basics

**141. 🟠 What is the difference between JDK, JRE and JVM?**

👉

| | JDK | JRE | JVM |
|---|---|---|---|
| Full form | Java Development Kit | Java Runtime Environment | Java Virtual Machine |
| Purpose | Develop and run | Run only | Execute bytecode |
| Contains | JRE + tools (javac, jar, javadoc, debugger) | JVM + core libraries | Class loader, execution engine, GC |
| Who needs it | Developers | Users running apps | Part of JRE |

🎯 **Interview Line:** JDK = JRE + development tools; JRE = JVM + libraries; JVM runs the bytecode.

⚠️ Since Java 11, Oracle doesn't ship a separate JRE download; you use the JDK (or build a custom runtime with jlink).

**142. 🟡 What is bytecode, and why is Java platform independent?**

👉 `javac` compiles `.java` source into `.class` files containing **bytecode**, an instruction set for the JVM rather than for a specific CPU. Each OS has its own JVM that understands the same bytecode, so the same `.class` file runs anywhere. The JVM itself is platform dependent; the bytecode is not.

**143. 🟡 What is the JIT compiler?**

👉 The Just-In-Time compiler is part of the JVM execution engine. The interpreter starts running bytecode immediately; the JIT detects "hot" methods that run often and compiles them into native machine code, so later calls run much faster.

**144. 🟡 What are the access modifiers in Java?**

👉

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| private | ✓ | ✗ | ✗ | ✗ |
| default (no keyword) | ✓ | ✓ | ✗ | ✗ |
| protected | ✓ | ✓ | ✓ | ✗ |
| public | ✓ | ✓ | ✓ | ✓ |

**145. 🟡 What is type casting? Widening vs narrowing.**

👉

- **Widening (implicit):** smaller to larger type, done automatically and safely. `int i = 10; long l = i;`
- **Narrowing (explicit):** larger to smaller type, needs a cast and may lose data. `double d = 9.7; int i = (int) d; // 9`

**146. 🟢 What is `var` in Java?**

👉 Introduced in Java 10 for **local variable type inference**: the compiler infers the type from the right side. `var list = new ArrayList<String>();`

- Only for local variables with an initializer; not for fields, method parameters or return types.
- Java is still statically typed; the type is fixed at compile time.

## 🔹 OOPs (Extra)

**147. 🟡 What is the difference between inheritance and composition?**

👉

| Inheritance | Composition |
|---|---|
| IS-A relationship (Car is a Vehicle) | HAS-A relationship (Car has an Engine) |
| Uses `extends` | Holds an object as a field |
| Tight coupling; fixed at compile time | Loose coupling; can change at runtime |

🎯 **Interview Line:** Prefer composition over inheritance; use inheritance only for a true IS-A relationship.

**148. 🟡 What are association, aggregation and composition?**

👉

- **Association:** a general relationship between two classes (Teacher and Student).
- **Aggregation:** a weak HAS-A; the part can exist without the whole (Department has Employees; employees still exist if the department is removed).
- **Composition:** a strong HAS-A; the part can't exist without the whole (House has Rooms).

**149. 🟡 Can a constructor be private, final, static or inherited?**

👉

- **private:** yes; used in Singleton and utility classes to stop object creation.
- **final / static / abstract:** no; compile error.
- **Inherited:** no; constructors are not inherited, but a child calls the parent's using `super()`.

**150. 🟡 What is constructor chaining?**

👉 Calling one constructor from another: within the same class using `this(...)`, or the parent's using `super(...)`. It avoids repeating initialization code. The call must be the first statement.

```java
class Order {
    Order() { this("NEW"); }
    Order(String status) { this.status = status; }
}
```

**151. 🟠 What is a covariant return type?**

👉 An overriding method can return a **subtype** of the parent method's return type.

```java
class Animal { Animal get() { return this; } }
class Dog extends Animal { @Override Dog get() { return this; } }
```

**152. 🟡 Can we overload the main method?**

👉 Yes. You can write `main(int x)` and other versions, but the JVM always starts with `public static void main(String[] args)`. The other versions run only if you call them.

**153. 🟡 Can an abstract class have a constructor?**

👉 Yes. You can't create an object of it directly, but its constructor runs when a subclass object is created (through `super()`), to initialize the common fields.

**154. 🟠 How does Java handle the diamond problem with default methods?**

👉 If a class implements two interfaces with the same default method, compilation fails until the class overrides it. Inside, it can choose one:

```java
class C implements A, B {
    public void hello() { A.super.hello(); }
}
```

Rule order: class methods win over interface defaults; a more specific interface wins over its parent.

**155. 🟡 What is the Object class? Name its important methods.**

👉 `java.lang.Object` is the parent of every class. Important methods: `equals()`, `hashCode()`, `toString()`, `getClass()`, `clone()`, `wait()`, `notify()`, `notifyAll()`, and `finalize()` (deprecated).

## 🔹 Strings (Extra)

**156. 🔴 Why is String immutable in Java?**

👉

- **String pool:** many references share one literal; if it could change, all of them would see the change.
- **Security:** strings hold file paths, URLs, DB usernames and class names; they can't be changed after validation.
- **Thread safety:** immutable objects are safe to share without synchronization.
- **Hashcode caching:** the hash is computed once, which makes String a fast, reliable HashMap key.

**157. 🔴 How many objects are created by `String s = new String("Hello");`?**

👉 Up to **two**: one `"Hello"` literal in the String pool (only if it isn't already there) and one new String object in the heap. `s` points to the heap object.

**158. 🔴 What does `intern()` do?**

👉 It returns the pooled copy of the string, adding it to the pool if it isn't there.

```java
String a = new String("Java").intern();
String b = "Java";
System.out.println(a == b); // true
```

**159. 🟠 Compare String, StringBuffer and StringBuilder.**

👉

| | String | StringBuffer | StringBuilder |
|---|---|---|---|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | Yes (synchronized) | No |
| Speed | Slow for many changes | Medium | Fastest |
| Introduced | Java 1.0 | Java 1.0 | Java 1.5 |
| Use when | Value doesn't change | Many changes, shared across threads | Many changes, single thread (most cases) |

## 🔹 Exceptions (Extra)

**160. 🔴 How do you create a custom exception?**

👉 Extend `Exception` for a checked exception, or `RuntimeException` for an unchecked one.

```java
public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(String orderId) {
        super("Order not found: " + orderId);
    }
}
```

🎯 **Interview Line:** In Spring projects, business exceptions are usually unchecked and mapped to HTTP responses in a `@RestControllerAdvice`.

**161. 🔴 What is try-with-resources?**

👉 Java 7 feature that automatically closes resources implementing `AutoCloseable` (files, connections, streams) at the end of the try block, even if an exception occurs. No finally block needed.

```java
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    System.out.println(br.readLine());
} catch (IOException e) {
    e.printStackTrace();
}
```

**162. 🔴 What is multi-catch?**

👉 Java 7 lets one catch block handle several unrelated exceptions:

```java
catch (IOException | SQLException e) { log.error("Failed", e); }
```

The exceptions can't be parent and child of each other.

**163. 🔴 If both try and finally have a return statement, which value is returned?**

👉 The **finally** return wins and overrides the try's return (and even hides an exception thrown in try). That is why returning from finally is bad practice.

```java
int test() {
    try { return 1; }
    finally { return 2; }   // method returns 2
}
```

**164. 🔴 Name the common runtime exceptions and their causes.**

👉

| Exception | Cause |
|---|---|
| NullPointerException | Calling a method on a null reference |
| ArrayIndexOutOfBoundsException | Invalid array index |
| ClassCastException | Wrong downcast |
| NumberFormatException | `Integer.parseInt("abc")` |
| ArithmeticException | Division by zero (integers) |
| ConcurrentModificationException | Modifying a collection while iterating over it |
| IllegalArgumentException | Invalid method argument |
| IllegalStateException | Method called at the wrong time |

## 🔹 Collections (Extra)

**165. 🟡 Explain the Collection hierarchy.**

👉

```
Iterable
   └── Collection
         ├── List  → ArrayList, LinkedList, Vector
         ├── Set   → HashSet → LinkedHashSet
         │          └── SortedSet → TreeSet
         └── Queue → PriorityQueue
                   └── Deque → ArrayDeque, LinkedList

Map (separate) → HashMap → LinkedHashMap
               → TreeMap (SortedMap)
               → Hashtable, ConcurrentHashMap
```

**166. 🟠 What is the difference between ArrayList and LinkedList?**

👉

| ArrayList | LinkedList |
|---|---|
| Dynamic array | Doubly linked list |
| Fast random access: get(i) is O(1) | get(i) is O(n) |
| Insert/delete in the middle is slow (shifting) | Insert/delete is fast once at the node |
| Less memory per element | More memory (prev/next references) |
| Best for read-heavy lists | Best for frequent add/remove at the ends |

🎯 **Interview Line:** ArrayList is the default choice; LinkedList rarely wins in practice except as a queue.

**167. 🟠 What is the difference between HashSet, LinkedHashSet and TreeSet?**

👉

| | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Order | No order | Insertion order | Sorted |
| Backed by | HashMap | LinkedHashMap | TreeMap (Red-Black tree) |
| add/contains | O(1) | O(1) | O(log n) |
| Null | One null | One null | No null |

**168. 🟠 What is the difference between HashMap, LinkedHashMap and TreeMap?**

👉

| | HashMap | LinkedHashMap | TreeMap |
|---|---|---|---|
| Order | No order | Insertion (or access) order | Sorted by key |
| get/put | O(1) | O(1) | O(log n) |
| Null key | One allowed | One allowed | Not allowed |
| Use | General purpose | LRU cache (access order) | Sorted data, range queries |

**169. 🟠 What is the difference between HashMap and Hashtable?**

👉

| HashMap | Hashtable |
|---|---|
| Not synchronized | Synchronized (every method) |
| Allows one null key and null values | No null keys or values |
| Faster | Slower; legacy class |

Use ConcurrentHashMap instead of Hashtable for thread safety.

**170. 🟠 What are fail-fast and fail-safe iterators?**

👉

- **Fail-fast:** throw `ConcurrentModificationException` if the collection is structurally modified while iterating (ArrayList, HashMap). They track a `modCount`.
- **Fail-safe (weakly consistent):** don't throw; they work on a copy or a concurrent structure (CopyOnWriteArrayList, ConcurrentHashMap). They may not show the latest changes.

**171. 🟠 How do you remove elements while iterating over a list?**

👉 Don't call `list.remove()` inside a for-each loop (it throws ConcurrentModificationException). Use:

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().isEmpty()) it.remove();
}
// or, Java 8:
list.removeIf(String::isEmpty);
```

`ListIterator` additionally moves backwards and can `add()` and `set()`.

**172. 🟠 What is the difference between List, Set and Map?**

👉

| List | Set | Map |
|---|---|---|
| Ordered, index-based | Unique elements | Key-value pairs; unique keys |
| Allows duplicates | No duplicates | Duplicate values allowed |
| ArrayList, LinkedList | HashSet, TreeSet | HashMap, TreeMap |

**173. 🟠 What is the difference between List.of(), Collections.unmodifiableList() and Arrays.asList()?**

👉

| | List.of() (Java 9) | Collections.unmodifiableList() | Arrays.asList() |
|---|---|---|---|
| Add/remove | ✗ | ✗ | ✗ (fixed size) |
| set() | ✗ | ✗ | ✓ |
| Nulls | ✗ | ✓ | ✓ |
| Reflects changes to source | No source | Yes (read-only view) | Yes (backed by the array) |

All three throw `UnsupportedOperationException` on blocked operations.

**174. 🟠 What are Queue, Deque and PriorityQueue?**

👉

- **Queue:** FIFO; `offer()`, `poll()`, `peek()`.
- **Deque:** add or remove at both ends; `ArrayDeque` is the best choice for a stack or queue (faster than Stack and LinkedList).
- **PriorityQueue:** removes elements in priority order (a min-heap by default, or by a Comparator); add/poll are O(log n). Used for top-K problems and scheduling.

## 🔹 Other Concepts (Extra)

**175. 🟡 What is the difference between a shallow copy and a deep copy?**

👉

- **Shallow copy:** copies field values; nested objects are shared between the copy and the original (default `clone()`).
- **Deep copy:** copies nested objects too, so the copy is fully independent.
- Prefer copy constructors or factory methods over `clone()`.

**176. 🟡 What are the transient keyword and serialVersionUID?**

👉

- **transient:** marks a field to be skipped during serialization (passwords, derived values). After deserialization it gets a default value.
- **serialVersionUID:** a version number for a Serializable class. If the sender's and receiver's versions don't match, deserialization throws `InvalidClassException`. Declare it explicitly so small changes don't break compatibility.

**177. 🟢 What is an enum?**

👉 A special type for a fixed set of constants. Enums can have fields, constructors and methods, are type-safe, work in switch, and are thread-safe singletons by design.

```java
enum OrderStatus {
    NEW("N"), ACTIVE("A"), CANCELLED("C");
    private final String code;
    OrderStatus(String code) { this.code = code; }
    public String getCode() { return code; }
}
```

# PART C: Advanced Questions

## 🔹 JVM Internals

**178. 🔴 Explain the JVM memory areas in detail.**

👉

| Area | Shared? | Stores |
|---|---|---|
| Heap | All threads | Objects and arrays; split into Young generation (Eden + 2 Survivor spaces) and Old generation |
| Metaspace (Java 8+) | All threads | Class metadata, method code, static variable references; uses native memory (replaced PermGen) |
| Stack | One per thread | A frame per method call: local variables, operand stack, return address |
| PC register | One per thread | Address of the current instruction |
| Native method stack | One per thread | Frames for native (C/C++) methods |

⚠️ Since Java 7 the String pool is in the heap; since Java 8 PermGen is gone and replaced by Metaspace.

**179. 🔴 How does class loading work?**

👉

1. **Loading:** a class loader finds the `.class` file and loads it.
2. **Linking:** verify the bytecode, prepare memory for static fields (default values), resolve references.
3. **Initialization:** run static initializers and static blocks.

Class loaders: **Bootstrap** (core classes like java.lang), **Platform** (formerly Extension), **Application** (your classpath).

They use the **parent delegation model**: a loader first asks its parent, so core classes like `java.lang.String` can't be replaced by your own version.

**180. 🔴 How does garbage collection work internally?**

👉

- An object becomes eligible for GC when it is no longer reachable from any **GC root** (stack local variables, static fields, active threads).
- **Generational idea:** most objects die young.
  - New objects go to **Eden**.
  - A **minor GC** clears Eden and moves survivors to a Survivor space.
  - Objects that survive several minor GCs are promoted to the **Old generation**.
  - A **major/full GC** cleans the Old generation; it is slower and can pause the application.
- **G1** (default since Java 9) splits the heap into regions and collects the ones with the most garbage first, aiming for short, predictable pauses.
- **ZGC** keeps pauses in milliseconds even for very large heaps.
- `System.gc()` is only a request; the JVM may ignore it.

**181. 🔴 What is the difference between StackOverflowError and OutOfMemoryError?**

👉

| StackOverflowError | OutOfMemoryError |
|---|---|
| Thread's stack is full | Heap (or Metaspace) is full |
| Usually infinite or very deep recursion | Memory leak, very large data, or too small -Xmx |
| Fix: base case, iteration, or -Xss | Fix: find the leak with a heap dump, increase -Xmx, process data in chunks |

Both are `Error`s, not exceptions; don't catch them in normal code.

**182. 🟢 What are strong, weak, soft and phantom references?**

👉

- **Strong:** normal reference; the object is never collected while it is reachable.
- **Soft:** collected only when memory is low; useful for memory-sensitive caches.
- **Weak:** collected at the next GC if only weak references remain; used by `WeakHashMap`.
- **Phantom:** used to know when an object has been collected, for cleanup (with `Cleaner`), replacing `finalize()`.

## 🔹 Collections Internals

**183. 🔴 Explain how HashMap works internally (put and get).**

👉 HashMap is an array of buckets (`Node<K,V>[] table`, default size 16).

**put(key, value):**

1. Compute `hash = key.hashCode() ^ (h >>> 16)` (mixes high bits into low bits).
2. Bucket index = `hash & (n - 1)`.
3. If the bucket is empty, add a new node.
4. If not, walk the bucket: if a node has the same hash **and** `equals()` is true, replace its value; otherwise add a node at the end (linked list).
5. If the bucket has more than 8 nodes and the table is at least 64, convert it to a Red-Black tree.
6. If size exceeds capacity × 0.75, resize (double) and redistribute.

**get(key):** compute the hash and index, then walk the bucket comparing hash and `equals()`.

- Average O(1); worst case O(log n) with treeified buckets (O(n) before Java 8).
- Null key always goes to bucket 0.

🎯 **Interview Line:** hashCode finds the bucket, equals finds the entry; good hashCode distribution keeps it O(1).

**184. 🔴 Why is HashMap capacity always a power of 2?**

👉 So the bucket index can be computed with a fast bitwise AND, `hash & (n - 1)`, instead of a slower modulo. It also makes resizing simple: each entry either stays at the same index or moves to `index + oldCapacity`.

**185. 🔴 What happens if you change a key object's fields after putting it in a HashMap?**

👉 Its `hashCode()` changes, so `get()` looks in a different bucket and returns `null`, even though the entry is still in the map. The entry is effectively lost (and becomes a memory leak). That is why keys should be immutable, like String, Integer or records.

**186. 🔴 How does ConcurrentHashMap work internally in Java 8+? Why doesn't it allow null?**

👉

- No global lock. Reads are lock-free (volatile reads).
- Writing to an **empty bucket** uses CAS (compare-and-swap) without locking.
- Writing to a **non-empty bucket** locks only that bucket's first node (`synchronized`).
- Resizing is shared: multiple threads help move buckets.
- `size()` is computed from counter cells, so it is an estimate under heavy concurrency.
- Compound operations should use atomic methods: `putIfAbsent()`, `computeIfAbsent()`, `merge()`.

**Why no null:** in a concurrent map, `get(key) == null` would be ambiguous: is the key missing, or mapped to null? Another thread could change it between `containsKey()` and `get()`, so nulls are banned.

**187. 🟠 How does ArrayList grow internally?**

👉 It is backed by an `Object[]`. The first add on a default list creates capacity 10. When the array is full, it grows to about **1.5×** (`old + old >> 1`) and copies the elements with `Arrays.copyOf()`. Adding at the end is amortized O(1); if you know the size, pass it in the constructor to avoid repeated copying.

**188. 🟡 What is CopyOnWriteArrayList?**

👉 A thread-safe List that creates a **new copy of the array on every write**. Reads need no locking and iterators never throw ConcurrentModificationException. Good for read-heavy, rarely changed lists (listeners, configuration); bad for frequent writes.

**189. 🟡 How does TreeMap work, and why should compareTo be consistent with equals?**

👉 TreeMap is a Red-Black tree sorted by keys (natural order or a Comparator); get, put and remove are O(log n). It uses `compareTo()`/`compare()` instead of `equals()` to find keys. If `compareTo()` returns 0 for two keys that aren't `equals()`, TreeMap treats them as the same key and one overwrites the other.

## 🔹 Objects and Immutability

**190. 🔴 What are the equals() and hashCode() contracts?**

👉

**equals():** reflexive (`a.equals(a)`), symmetric, transitive, consistent, and `a.equals(null)` is false.

**hashCode():**

- If `a.equals(b)`, then `a.hashCode() == b.hashCode()` must be true.
- Equal hash codes don't mean the objects are equal (collisions are allowed).
- It must return the same value while the object is unchanged.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Employee e)) return false;
    return id == e.id && Objects.equals(name, e.name);
}
@Override
public int hashCode() { return Objects.hash(id, name); }
```

**191. 🔴 How do you create an immutable class?**

👉

1. Make the class `final` so it can't be extended.
2. Make all fields `private final`.
3. No setters.
4. Initialize everything in the constructor.
5. **Defensive copies** of mutable fields: copy in the constructor and return copies (or unmodifiable views) from getters.

```java
public final class Customer {
    private final String name;
    private final List<String> phones;

    public Customer(String name, List<String> phones) {
        this.name = name;
        this.phones = List.copyOf(phones);
    }
    public String getName() { return name; }
    public List<String> getPhones() { return phones; }  // already unmodifiable
}
```

Or use a `record`, adding defensive copies for mutable components.

**192. 🟡 Why use char[] instead of String for passwords?**

👉 A String is immutable and may stay in the pool or heap until GC, so a memory dump could expose it. A `char[]` can be cleared (`Arrays.fill(pwd, '0')`) right after use, and it isn't accidentally printed in logs as plain text.

**193. 🟡 Why is String a good HashMap key?**

👉 It is immutable (the hash can't change after insertion), it caches its hash code, and it implements `equals()` and `hashCode()` correctly.

## 🔹 Advanced Language Features

**194. 🟡 What is the difference between a static nested class and an inner class?**

👉

| Static nested class | Inner (non-static) class |
|---|---|
| No reference to an outer object | Holds a hidden reference to the outer object |
| Created with `new Outer.Nested()` | Created with `outer.new Inner()` |
| Can access only static outer members | Can access all outer members |

⚠️ An inner class object keeps its outer object alive. If an inner object lives long (a listener, a task in a thread pool), the outer object can't be garbage collected: a memory leak. Prefer static nested classes unless you need the outer instance.

**195. 🟡 Can an interface have private methods?**

👉 Yes, since **Java 9**. Private (and private static) methods share code between default methods without exposing it to implementing classes.

**196. 🟡 What are the limitations of records?**

👉

- Fields are final; no setters.
- Can't extend another class (they implicitly extend `java.lang.Record`), but can implement interfaces.
- Can't declare extra instance fields (static fields are allowed).
- Immutability is shallow: a `List` component can still be modified unless you copy it.
- Not usable as JPA entities (entities need a no-arg constructor and mutable fields); fine for DTOs.

**197. 🟡 What are type erasure and wildcards in generics?**

👉

- **Type erasure:** generic types exist only at compile time. At runtime, `List<String>` and `List<Integer>` are both just `List`. So you can't do `new T()`, `T[]`, or `instanceof List<String>`.
- **Wildcards:**
  - `<?>`: any type.
  - `<? extends Number>`: Number or a subtype; you can **read** as Number but can't add (a **producer**).
  - `<? super Integer>`: Integer or a supertype; you can **add** Integers (a **consumer**).
- **PECS:** Producer Extends, Consumer Super. Example: `Collections.copy(List<? super T> dest, List<? extends T> src)`.

**198. 🟠 What are the exception rules for method overriding?**

👉

- The overriding method can throw fewer or narrower **checked** exceptions, or none.
- It can't throw new or broader checked exceptions.
- It can throw any **unchecked** exceptions.

```java
class Parent { void read() throws IOException {} }
class Child extends Parent {
    @Override void read() throws FileNotFoundException {}  // OK: narrower
    // void read() throws Exception {}                     // compile error
}
```

**199. 🟠 How can a Singleton be broken, and how do you prevent it?**

👉

| Way to break it | Prevention |
|---|---|
| Reflection calls the private constructor | Throw an exception in the constructor if the instance already exists |
| Serialization creates a new object on deserialize | Add `readResolve()` returning the instance |
| Cloning | Override `clone()` to throw `CloneNotSupportedException` |
| Two threads call lazy getInstance() at once | Double-checked locking with `volatile`, or eager initialization |

```java
// Lazy, thread-safe
class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) instance = new Singleton();
            }
        }
        return instance;
    }
}

// Simplest and safest against all of the above
enum ConfigManager { INSTANCE; }
```

🎯 **Interview Line:** In Spring you rarely write a Singleton yourself: beans are singleton-scoped by default.

**200. 🟠 What is the Integer cache? Explain `Integer a = 127, b = 127; a == b`.**

👉 Autoboxing uses `Integer.valueOf()`, which caches Integer objects from **-128 to 127**.

```java
Integer a = 127, b = 127;
System.out.println(a == b);       // true  (same cached object)
Integer c = 128, d = 128;
System.out.println(c == d);       // false (two different objects)
System.out.println(c.equals(d));  // true
```

⚠️ Always compare wrapper objects with `equals()`, never `==`.

**201. 🟢 How do you handle checked exceptions inside a lambda?**

👉 Standard functional interfaces (Function, Consumer) don't declare checked exceptions, so you can't throw them directly from a lambda. Options:

- Catch inside the lambda and wrap it in an unchecked exception (`UncheckedIOException`).
- Write your own functional interface that declares `throws Exception`.
- Move the code into a helper method that handles the exception.

```java
files.forEach(f -> {
    try { process(f); }
    catch (IOException e) { throw new UncheckedIOException(e); }
});
```

# PART D: Scenario Questions

## 🔹 Debugging and Production Scenarios

**202. 🔴 Scenario: Your service crashes in production with OutOfMemoryError: Java heap space. How do you find the cause?**

👉

1. Make sure the JVM writes a heap dump on OOM: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/logs`.
2. Open the dump in Eclipse MAT or VisualVM and check the **dominator tree** / leak suspects: which objects hold the most memory and who references them.
3. Common causes: a static Map or cache that only grows, loading a whole table or file into memory, unclosed resources, objects stuck in ThreadLocal, or inner-class references.
4. Check GC logs for steadily growing old-generation usage (a leak) versus one sudden spike (one big request).
5. Fix the root cause (bounded cache, pagination, streaming, closing resources); raising `-Xmx` only hides a leak.

**203. 🔴 Scenario: You put an object in a HashMap, but get() with an equal-looking key returns null. Why?**

👉

- The key class doesn't override `equals()` and `hashCode()`, so two objects with the same data are treated as different keys; or
- Only `equals()` is overridden, so the hash codes differ and `get()` searches the wrong bucket; or
- A key field was changed after `put()`, so its hash code changed (Q185).

Fix: override both methods using the same fields, and make key classes immutable (or use a record).

**204. 🟡 Scenario: Your code throws ConcurrentModificationException while removing items from a list in a for-each loop. How do you fix it?**

👉 The for-each loop uses an iterator, and `list.remove()` changes the list behind the iterator's back (`modCount` changes). Fix with `list.removeIf(condition)`, `iterator.remove()`, or by collecting a new filtered list with streams. If several threads share the list, use `CopyOnWriteArrayList` or synchronization.

**205. 🟡 Scenario: A report method builds a big string with `+=` inside a loop of 100,000 records and is very slow. Why, and how do you fix it?**

👉 Each `+=` on a String creates a new String and copies all previous characters, so the loop is O(n²) in copying and creates lots of garbage. Use a `StringBuilder` (with an initial capacity if you know the size), or `String.join()` / `Collectors.joining()`.

```java
StringBuilder sb = new StringBuilder(records.size() * 50);
for (Record r : records) sb.append(r.getId()).append(',');
```

**206. 🟡 Scenario: You get a NullPointerException in a chain like `order.getCustomer().getAddress().getCity()`. How do you prevent it?**

👉

- Java 14+ helpful NPE messages show exactly which part was null.
- Use `Optional` to chain safely:

```java
String city = Optional.ofNullable(order)
    .map(Order::getCustomer)
    .map(Customer::getAddress)
    .map(Address::getCity)
    .orElse("UNKNOWN");
```

- Validate inputs early (`Objects.requireNonNull()`, `@NotNull` validation), and return empty collections instead of null.

**207. 🟡 Scenario: Two threads in your service hang forever and requests stop being processed. How do you investigate?**

👉

1. Take a **thread dump** with `jstack <pid>` (or `jcmd <pid> Thread.print`, or from a monitoring tool).
2. The dump shows "Found one Java-level deadlock" and which thread holds which lock and waits for which.
3. Fix: acquire locks in a **consistent order**, use `tryLock(timeout)`, reduce the size of synchronized blocks, or avoid shared locks with concurrent collections and immutable data.

**208. 🟡 Scenario: A colleague's code has `catch (Exception e) { }`. What is wrong with it?**

👉 The exception is **swallowed**: the error disappears, the program continues in a bad state, and nobody can debug it. Also, catching `Exception` is too broad. Fix:

- Catch the specific exception you can handle.
- Log it with the stack trace: `log.error("Failed to process order {}", orderId, e);`
- If you can't handle it, rethrow it, or wrap it in a custom exception that keeps the cause.

**209. 🔴 Scenario: You add Employee objects to a HashSet but get duplicates. Why?**

👉 `equals()` was overridden but `hashCode()` wasn't (or neither was). Equal employees get different hash codes, land in different buckets, and HashSet never calls `equals()` to compare them. Override both using the same fields (for example, employee id).

**210. 🟠 Scenario: `if (orderCount == expectedCount)` works in testing but fails in production for larger numbers. Both are Integer. Why?**

👉 `==` compares references for wrapper objects. Values from -128 to 127 come from the Integer cache, so the test passed with small numbers; larger values are different objects, so `==` is false. Use `equals()`, or `intValue()` comparisons (watch out for null).

## 🔹 Design and Coding Scenarios

**211. 🟠 Scenario: Sort a list of employees by salary (highest first), then by name.**

👉

```java
employees.sort(Comparator.comparingDouble(Employee::getSalary).reversed()
                         .thenComparing(Employee::getName));
```

**212. 🔴 Scenario: Count how many times each character appears in a string.**

👉

```java
// Classic way
Map<Character, Integer> count = new HashMap<>();
for (char c : str.toCharArray()) {
    count.put(c, count.getOrDefault(c, 0) + 1);
}

// Streams
Map<Character, Long> freq = str.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

**213. 🔴 Scenario: Find the duplicate elements in a list.**

👉

```java
Set<Integer> seen = new HashSet<>();
Set<Integer> duplicates = list.stream()
    .filter(n -> !seen.add(n))     // add() returns false if already present
    .collect(Collectors.toSet());
```

**214. 🔴 Scenario: Reverse a string without using reverse().**

👉

```java
char[] chars = str.toCharArray();
int left = 0, right = chars.length - 1;
while (left < right) {
    char temp = chars[left];
    chars[left++] = chars[right];
    chars[right--] = temp;
}
String reversed = new String(chars);
```

This is the two-pointer pattern: O(n) time, O(n) space for the char array.

**215. 🔴 Scenario: Design the exception handling for an order service.**

👉

- A base `OrderException extends RuntimeException`, with specific ones like `OrderNotFoundException`, `InvalidOrderStateException`, `DownstreamServiceException`.
- Each carries an error code and a message.
- A global `@RestControllerAdvice` maps them to HTTP status codes: 404 for not found, 400/409 for invalid state, 503 for downstream failures.
- Log technical details; return a clean error response to the client.
- Retryable failures (like a downstream timeout) are marked so the resubmit or trigger mechanism can retry them.

**216. 🟡 Scenario: You need to process a 5 GB file without running out of memory.**

👉 Don't load it all into memory. Read it line by line with a stream and try-with-resources, and process in batches:

```java
try (Stream<String> lines = Files.lines(Path.of("orders.csv"))) {
    lines.skip(1)
         .map(this::parse)
         .forEach(this::process);   // or collect into batches of 1000 for DB inserts
}
```

**217. 🟡 Scenario: A failed order is resubmitted, and the same order gets processed twice. How do you prevent it in Java?**

👉 Make processing **idempotent**:

- Give each request a unique key (order ID or transaction ID).
- Before processing, check whether that key is already processed: a DB unique constraint or a status column (`PROCESSING`, `COMPLETED`) updated atomically.
- In memory, `ConcurrentHashMap.putIfAbsent()` / `computeIfAbsent()` stops two threads processing the same key at once.
- If already completed, return the stored result instead of processing again.

🎯 **Interview Line:** Retries are safe only when the operation is idempotent; the unique business key plus a DB constraint is the real guarantee.

# PART E: Coding Programs

Write each one by hand first, then check. Interviewers watch for clean code, edge cases (null, empty, one element) and the time complexity.

## 🔹 String Programs

**218. 🔴 Write a program to check whether a string is a palindrome.**

👉 Two pointers from both ends; ignore case.

```java
static boolean isPalindrome(String s) {
    if (s == null) return false;
    String str = s.toLowerCase();
    int left = 0, right = str.length() - 1;
    while (left < right) {
        if (str.charAt(left++) != str.charAt(right--)) return false;
    }
    return true;
}
// isPalindrome("Madam") → true
```

Time O(n), space O(n) for the lowercase copy (O(1) if you compare with `Character.toLowerCase` instead).

**219. 🔴 Write a program to check whether two strings are anagrams.**

👉 Count characters: +1 for the first string, -1 for the second; all counts must end at 0.

```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < a.length(); i++) {
        count[a.charAt(i) - 'a']++;
        count[b.charAt(i) - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
// isAnagram("listen", "silent") → true
```

Time O(n), space O(1). (Assumes lowercase a-z; use a `HashMap<Character,Integer>` for any characters.)

**220. 🔴 Write a program to find the first non-repeating character in a string.**

👉 Count with a LinkedHashMap (keeps insertion order), then return the first with count 1.

```java
static Character firstNonRepeating(String s) {
    Map<Character, Integer> count = new LinkedHashMap<>();
    for (char c : s.toCharArray()) count.merge(c, 1, Integer::sum);
    for (Map.Entry<Character, Integer> e : count.entrySet()) {
        if (e.getValue() == 1) return e.getKey();
    }
    return null;
}
// firstNonRepeating("swiss") → 'w'
```

**221. 🔴 Write a program to count the frequency of each word in a sentence.**

👉

```java
String text = "java is fun and java is powerful";
Map<String, Long> freq = Arrays.stream(text.split("\\s+"))
    .collect(Collectors.groupingBy(w -> w, LinkedHashMap::new, Collectors.counting()));
System.out.println(freq); // {java=2, is=2, fun=1, and=1, powerful=1}
```

**222. 🔴 Write a program to reverse the words in a sentence.**

👉

```java
String s = "I love Java";
String[] words = s.trim().split("\\s+");
StringBuilder sb = new StringBuilder();
for (int i = words.length - 1; i >= 0; i--) {
    sb.append(words[i]);
    if (i > 0) sb.append(" ");
}
System.out.println(sb); // Java love I
```

**223. 🔴 Write a program to count vowels and consonants in a string.**

👉

```java
int vowels = 0, consonants = 0;
for (char c : str.toLowerCase().toCharArray()) {
    if (c >= 'a' && c <= 'z') {
        if ("aeiou".indexOf(c) != -1) vowels++;
        else consonants++;
    }
}
```

## 🔹 Array and Number Programs

**224. 🔴 Write a program to find the second highest number in an array.**

👉 One pass, tracking the largest and second largest; skips duplicates of the largest.

```java
static int secondHighest(int[] arr) {
    int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
    for (int n : arr) {
        if (n > first) {
            second = first;
            first = n;
        } else if (n > second && n != first) {
            second = n;
        }
    }
    if (second == Integer.MIN_VALUE) throw new IllegalArgumentException("No second highest");
    return second;
}
// secondHighest(new int[]{10, 40, 30, 40}) → 30
```

Streams version: `Arrays.stream(arr).boxed().distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst()` (O(n log n)).

**225. 🔴 Write a program to find the missing number in an array of 1 to n.**

👉 Expected sum minus actual sum. Use `long` to avoid overflow.

```java
static int missing(int[] arr, int n) {
    long expected = (long) n * (n + 1) / 2;
    long actual = 0;
    for (int x : arr) actual += x;
    return (int) (expected - actual);
}
// missing(new int[]{1, 2, 4, 5}, 5) → 3
```

**226. 🔴 Write a program to find the maximum and minimum in an array in one pass.**

👉

```java
int max = arr[0], min = arr[0];
for (int i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
    if (arr[i] < min) min = arr[i];
}
```

**227. 🔴 Write a program to remove duplicates from a list while keeping the order.**

👉

```java
List<Integer> unique = new ArrayList<>(new LinkedHashSet<>(list));
// or
List<Integer> unique2 = list.stream().distinct().collect(Collectors.toList());
```

**228. 🔴 Write a program to find the common elements of two lists.**

👉

```java
Set<Integer> setB = new HashSet<>(listB);
List<Integer> common = listA.stream()
    .filter(setB::contains)
    .distinct()
    .collect(Collectors.toList());
```

Using a HashSet makes it O(n + m) instead of O(n × m).

**229. 🔴 Write a program to print the Fibonacci series.**

👉

```java
int a = 0, b = 1;
for (int i = 0; i < n; i++) {
    System.out.print(a + " ");
    int next = a + b;
    a = b;
    b = next;
}
// n = 7 → 0 1 1 2 3 5 8
```

⚠️ The plain recursive version `fib(n-1) + fib(n-2)` is O(2^n). Mention that and use the loop (or memoization).

**230. 🔴 Write a program to find the factorial of a number.**

👉

```java
static long factorial(int n) {          // iterative
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
static long factorialRec(int n) {       // recursive
    return n <= 1 ? 1 : n * factorialRec(n - 1);
}
```

`long` overflows after 20!; use `BigInteger` for larger values.

**231. 🔴 Write a program to check whether a number is prime.**

👉 Check divisors only up to √n.

```java
static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long) i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

**232. 🔴 Write a program to swap two numbers without a third variable.**

👉

```java
int a = 5, b = 10;
a = a + b;   // 15
b = a - b;   // 5
a = a - b;   // 10
```

⚠️ `a + b` can overflow for very large ints; the XOR version (`a ^= b; b ^= a; a ^= b;`) avoids that.

# PART F: Output Questions

Predict the output before reading the answer. Interviewers use these to check that you really know the rules.

## 🔹 Initialization and OOP Output

**233. 🟠 What is the output of this static block, instance block and constructor code?**

```java
class Test {
    static { System.out.print("A "); }
    { System.out.print("B "); }
    Test() { System.out.print("C "); }
    public static void main(String[] args) {
        new Test();
        new Test();
    }
}
```

👉 `A B C B C`

- The static block runs once, when the class loads.
- The instance block and then the constructor run for every object.

**234. 🟠 What is the output when a child object is created?**

```java
class Parent {
    static { System.out.print("1 "); }
    { System.out.print("2 "); }
    Parent() { System.out.print("3 "); }
}
class Child extends Parent {
    static { System.out.print("4 "); }
    { System.out.print("5 "); }
    Child() { System.out.print("6 "); }
}
// new Child();
```

👉 `1 4 2 3 5 6`

- Static blocks first, parent before child (class loading).
- Then the parent's instance block and constructor, then the child's.

**235. 🟠 Which method is called with print(null)?**

```java
static void print(Object o) { System.out.println("Object"); }
static void print(String s) { System.out.println("String"); }
// print(null);
```

👉 `String`. The compiler picks the **most specific** type, and String is a subclass of Object.

⚠️ If you also add `print(Integer i)`, the call becomes a **compile error** (ambiguous): String and Integer are equally specific.

**236. 🟠 What does the static method call print?**

```java
class A { static void show() { System.out.println("A"); } }
class B extends A { static void show() { System.out.println("B"); } }
// A obj = new B();
// obj.show();
```

👉 `A`. Static methods are hidden, not overridden; the call uses the **reference type** (A).

**237. 🟠 What is the output when fields and methods have the same names?**

```java
class A { int x = 10; void show() { System.out.println("A"); } }
class B extends A { int x = 20; void show() { System.out.println("B"); } }
// A obj = new B();
// System.out.println(obj.x);
// obj.show();
```

👉

```
10
B
```

Fields are not polymorphic (they use the reference type); overridden methods are (they use the object type).

## 🔹 String and Number Output

**238. 🟠 What do these String comparisons print?**

```java
String s1 = "Java";
String s2 = "Ja" + "va";
String part = "Ja";
String s3 = part + "va";
System.out.println(s1 == s2);
System.out.println(s1 == s3);
System.out.println(s1 == s3.intern());
```

👉

```
true
false
true
```

- `"Ja" + "va"` is a compile-time constant, so it is the same pooled literal.
- `part + "va"` is built at runtime, so it is a new object.
- `intern()` returns the pooled copy.

**239. 🟠 What does this print, and why is s unchanged?**

```java
String s = "hello";
s.toUpperCase();
System.out.println(s);
s = s.concat(" world");
System.out.println(s);
```

👉

```
hello
hello world
```

String methods return a **new** String. Without assigning the result, the original doesn't change.

**240. 🟠 What do these char operations print?**

```java
System.out.println('a' + 'b');
System.out.println("" + 'a' + 'b');
System.out.println('a' + 1);
System.out.println((char) ('a' + 1));
```

👉

```
195
ab
98
b
```

char + char is int arithmetic ('a' = 97, 'b' = 98). Starting with a String makes it concatenation.

**241. 🟠 What do these divisions print?**

```java
System.out.println(5 / 2);
System.out.println(5 / 2.0);
System.out.println(1 / 0.0);
System.out.println(1 / 0);
```

👉

```
2
2.5
Infinity
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

Integer division drops the decimal. Floating-point division by zero gives Infinity; integer division by zero throws.

**242. 🟠 What are the values of i and j?**

```java
int i = 5;
int j = i++ + ++i;
System.out.println(i + " " + j);
```

👉 `7 12`

- `i++` uses 5, then i becomes 6.
- `++i` makes i 7 and uses 7.
- j = 5 + 7 = 12.

**243. 🟠 What does 0.1 + 0.2 print?**

```java
System.out.println(0.1 + 0.2 == 0.3);
System.out.println(0.1 + 0.2);
```

👉

```
false
0.30000000000000004
```

double can't represent 0.1 exactly. Use `BigDecimal` (created from a String, `new BigDecimal("0.1")`) for money, like order and pricing amounts.

## 🔹 Exceptions and Collections Output

**244. 🟠 What does this method return?**

```java
static int test() {
    int x = 10;
    try { return x; }
    finally { x = 20; }
}
```

👉 `10`. The return value is saved before finally runs; changing `x` in finally doesn't change it. (If finally itself has a `return`, that value wins: Q163.)

**245. 🟠 Does this code compile?**

```java
try {
    int a = 10 / 0;
} catch (Exception e) {
    System.out.println("Exception");
} catch (ArithmeticException e) {
    System.out.println("Arithmetic");
}
```

👉 **Compile error**: the ArithmeticException catch is unreachable because Exception already catches it. Always catch the child exception before the parent.

**246. 🟠 What is the size of the set?**

```java
class Emp {
    int id;
    Emp(int id) { this.id = id; }
}
Set<Emp> set = new HashSet<>();
set.add(new Emp(1));
set.add(new Emp(1));
System.out.println(set.size());
```

👉 `2`. Without `equals()` and `hashCode()`, the two objects are different, so both are added.

**247. 🟠 What happens when you add to Arrays.asList()?**

```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.set(0, 10);
list.add(4);
```

👉 `set()` works (the list becomes [10, 2, 3]), but `add()` throws `UnsupportedOperationException`: Arrays.asList returns a fixed-size list backed by the array. Use `new ArrayList<>(Arrays.asList(1, 2, 3))` to get a growable list.

# Java Foundation – Complete Learning Roadmap

A structured roadmap to master Java programming from fundamentals to advanced Core Java concepts using **JDK 21 LTS**.

## Learning Objectives

- Build strong Java programming fundamentals.
- Understand OOP principles and their practical implementation.
- Master Core Java, Collections Framework and Exception Handling.
- Understand JVM, memory management and multithreading.
- Learn modern Java features from Java 8 to Java 21.
- Prepare for technical interviews, MCQs and coding assessments.
- Establish a strong foundation for JDBC, Spring and Spring Boot.

---

# 00. Java Development Environment

- [ ] Introduction to Java
- [ ] History and evolution of Java
- [ ] Features of Java
- [ ] Java editions: Java SE, Jakarta EE and Java ME
- [ ] JDK vs JRE vs JVM
- [ ] Java installation and configuration
- [ ] Understanding JAVA_HOME and PATH
- [ ] Installing and configuring JDK 21
- [ ] IntelliJ IDEA setup
- [ ] Creating and executing a Java program
- [ ] Java source code compilation process
- [ ] Understanding bytecode
- [ ] Java program execution lifecycle
- [ ] Understanding classpath
- [ ] Using JShell
- [ ] Introduction to packages and imports
- [ ] Java naming conventions
- [ ] Compiling and executing Java programs using terminal

# 01. Java Language Fundamentals

## 1.1 Basic Syntax

- [ ] Structure of a Java program
- [ ] Main method and its syntax
- [ ] Understanding public, static and void
- [ ] Statements and expressions
- [ ] Comments: single-line, multi-line and documentation
- [ ] Identifiers and reserved keywords
- [ ] Naming conventions
- [ ] Case sensitivity in Java

## 1.2 Variables and Data Types

- [ ] Variables and their declaration
- [ ] Variable initialization
- [ ] Local variables
- [ ] Instance variables
- [ ] Static variables
- [ ] Primitive data types
- [ ] Reference data types
- [ ] Default values
- [ ] Type conversion
- [ ] Implicit type casting
- [ ] Explicit type casting
- [ ] Type promotion
- [ ] Variable scope and lifetime
- [ ] Constants and final keyword
- [ ] var keyword and type inference

## 1.3 Operators

- [ ] Arithmetic operators
- [ ] Unary operators
- [ ] Relational operators
- [ ] Logical operators
- [ ] Assignment operators
- [ ] Compound assignment operators
- [ ] Bitwise operators
- [ ] Shift operators
- [ ] Ternary operator
- [ ] instanceof operator
- [ ] Operator precedence and associativity
- [ ] Short-circuit evaluation
- [ ] Pre-increment vs post-increment

## 1.4 Input and Output

- [ ] System.out.print()
- [ ] System.out.println()
- [ ] System.out.printf()
- [ ] Formatting output
- [ ] Scanner class
- [ ] BufferedReader basics
- [ ] Taking user input
- [ ] Scanner next() vs nextLine()
- [ ] Handling input mismatches

# 02. Control Flow Statements

## 2.1 Conditional Statements

- [ ] if statement
- [ ] if-else statement
- [ ] Nested if-else
- [ ] else-if ladder
- [ ] switch statement
- [ ] Switch expressions (Java 14+)
- [ ] Nested switch
- [ ] Ternary conditional operator

## 2.2 Looping Statements

- [ ] for loop
- [ ] while loop
- [ ] do-while loop
- [ ] Enhanced for loop
- [ ] Nested loops
- [ ] Infinite loops
- [ ] break statement
- [ ] continue statement
- [ ] Labeled break and continue

# 03. Methods and Functions

- [ ] Introduction to methods
- [ ] Method declaration and definition
- [ ] Method invocation
- [ ] Method parameters and arguments
- [ ] Return types
- [ ] Void methods
- [ ] Method overloading
- [ ] Method signature
- [ ] Pass-by-value in Java
- [ ] Variable arguments (varargs)
- [ ] Static methods
- [ ] Instance methods
- [ ] Recursive methods
- [ ] Method scope and local variables
- [ ] Command-line arguments
- [ ] Stack frame and method execution

# 04. Arrays

## 4.1 Array Fundamentals

- [ ] Introduction to arrays
- [ ] Array declaration and initialization
- [ ] Array creation using new
- [ ] Array indexing
- [ ] Array traversal
- [ ] Array length property
- [ ] Default values in arrays
- [ ] Array memory representation
- [ ] Anonymous arrays

## 4.2 Array Operations

- [ ] Insertion and deletion
- [ ] Searching elements
- [ ] Updating elements
- [ ] Finding maximum and minimum
- [ ] Reversing an array
- [ ] Sorting an array
- [ ] Copying arrays
- [ ] Cloning arrays
- [ ] Comparing arrays
- [ ] Arrays utility class

## 4.3 Multidimensional Arrays

- [ ] Two-dimensional arrays
- [ ] Three-dimensional arrays
- [ ] Jagged arrays
- [ ] Matrix operations
- [ ] Enhanced for loop with multidimensional arrays

# 05. Strings

- [ ] Introduction to String
- [ ] String declaration and creation
- [ ] String immutability
- [ ] String Constant Pool
- [ ] String literals vs new String()
- [ ] String comparison using == and equals()
- [ ] equalsIgnoreCase()
- [ ] compareTo()
- [ ] String concatenation
- [ ] String methods
- [ ] substring()
- [ ] charAt()
- [ ] indexOf() and lastIndexOf()
- [ ] contains()
- [ ] startsWith() and endsWith()
- [ ] replace()
- [ ] split()
- [ ] trim()
- [ ] strip() (Java 11+)
- [ ] isBlank() and isEmpty()
- [ ] StringBuilder
- [ ] StringBuffer
- [ ] String vs StringBuilder vs StringBuffer
- [ ] String formatting
- [ ] Text Blocks (Java 15+)
- [ ] String performance considerations

# 06. Object-Oriented Programming (OOP)

## 6.1 Classes and Objects

- [ ] Introduction to OOP
- [ ] Class and object
- [ ] Object creation
- [ ] Instance variables and methods
- [ ] Static variables and methods
- [ ] this keyword
- [ ] Object initialization
- [ ] Object references
- [ ] Anonymous objects

## 6.2 Constructors

- [ ] Introduction to constructors
- [ ] Default constructor
- [ ] No-argument constructor
- [ ] Parameterized constructor
- [ ] Constructor overloading
- [ ] Constructor chaining
- [ ] this() constructor call
- [ ] super() constructor call
- [ ] Private constructors
- [ ] Constructor vs method
- [ ] Initialization blocks

## 6.3 Encapsulation

- [ ] Introduction to encapsulation
- [ ] Data hiding
- [ ] Access through getters and setters
- [ ] Access modifiers
- [ ] public, private, protected and default
- [ ] Access control across packages

## 6.4 Inheritance

- [ ] Introduction to inheritance
- [ ] extends keyword
- [ ] Single inheritance
- [ ] Multilevel inheritance
- [ ] Hierarchical inheritance
- [ ] Why Java does not support multiple class inheritance
- [ ] super keyword
- [ ] Method overriding
- [ ] Constructor execution in inheritance
- [ ] IS-A relationship
- [ ] Inheritance vs composition

## 6.5 Polymorphism

- [ ] Introduction to polymorphism
- [ ] Compile-time polymorphism
- [ ] Runtime polymorphism
- [ ] Method overloading
- [ ] Method overriding
- [ ] Dynamic method dispatch
- [ ] Upcasting
- [ ] Downcasting
- [ ] Covariant return types
- [ ] Static method hiding
- [ ] Runtime vs compile-time binding

## 6.6 Abstraction

- [ ] Introduction to abstraction
- [ ] Abstract classes
- [ ] Abstract methods
- [ ] Interfaces
- [ ] Interface implementation
- [ ] Multiple interface inheritance
- [ ] Default methods in interfaces
- [ ] Static methods in interfaces
- [ ] Private interface methods
- [ ] Functional interfaces
- [ ] Abstract class vs interface

## 6.7 Other OOP Concepts

- [ ] Association
- [ ] Aggregation
- [ ] Composition
- [ ] Coupling and cohesion
- [ ] Object class
- [ ] toString()
- [ ] equals()
- [ ] hashCode()
- [ ] getClass()
- [ ] clone() basics
- [ ] instanceof operator
- [ ] final keyword with variables, methods and classes
- [ ] Nested classes
- [ ] Inner classes
- [ ] Static nested classes
- [ ] Local inner classes
- [ ] Anonymous inner classes
- [ ] Packages and access control

# 07. Java Memory Management and JVM Internals

- [ ] JVM architecture
- [ ] Class Loader subsystem
- [ ] Loading, linking and initialization
- [ ] Runtime Data Areas
- [ ] Method Area
- [ ] Heap memory
- [ ] Java Virtual Machine Stacks
- [ ] PC Register
- [ ] Native Method Stack
- [ ] Execution Engine
- [ ] JIT Compiler
- [ ] Garbage Collection
- [ ] Garbage Collector algorithms (overview)
- [ ] Object eligibility for garbage collection
- [ ] Strong, weak, soft and phantom references
- [ ] Stack vs Heap memory
- [ ] Memory leaks in Java
- [ ] OutOfMemoryError
- [ ] StackOverflowError
- [ ] Java memory model basics
- [ ] JVM vs JRE vs JDK

# 08. Exception Handling

- [ ] Introduction to exceptions
- [ ] Exception hierarchy
- [ ] Throwable class
- [ ] Error vs Exception
- [ ] Checked exceptions
- [ ] Unchecked exceptions
- [ ] try block
- [ ] catch block
- [ ] Multiple catch blocks
- [ ] Nested try blocks
- [ ] finally block
- [ ] throw keyword
- [ ] throws keyword
- [ ] Custom exceptions
- [ ] Exception propagation
- [ ] Exception handling with inheritance
- [ ] Try-with-resources
- [ ] AutoCloseable and Closeable
- [ ] Suppressed exceptions
- [ ] Best practices for exception handling

# 09. Wrapper Classes and Object Utilities

- [ ] Primitive vs reference types
- [ ] Wrapper classes
- [ ] Autoboxing
- [ ] Unboxing
- [ ] Parsing strings into primitives
- [ ] valueOf() vs parseInt()
- [ ] Integer caching
- [ ] Object class methods
- [ ] equals() and hashCode() contract
- [ ] Comparable interface
- [ ] Comparator interface
- [ ] compareTo()
- [ ] compare()
- [ ] Shallow copy vs deep copy

# 10. Collections Framework

## 10.1 Fundamentals

- [ ] Introduction to Collections Framework
- [ ] Collection interface
- [ ] Collections vs Collection
- [ ] Iterable interface
- [ ] List, Set, Queue and Deque
- [ ] Map interface
- [ ] Collection hierarchy
- [ ] Generics in collections
- [ ] Iterators
- [ ] ListIterator
- [ ] Enhanced for loop
- [ ] Iterator vs ListIterator

## 10.2 List

- [ ] ArrayList
- [ ] LinkedList
- [ ] Vector
- [ ] Stack
- [ ] ArrayList vs LinkedList
- [ ] ArrayList vs Vector
- [ ] Fail-fast iterators

## 10.3 Set

- [ ] HashSet
- [ ] LinkedHashSet
- [ ] TreeSet
- [ ] HashSet vs TreeSet
- [ ] Hashing fundamentals
- [ ] equals() and hashCode() in HashSet

## 10.4 Queue and Deque

- [ ] Queue interface
- [ ] PriorityQueue
- [ ] ArrayDeque
- [ ] Deque interface
- [ ] Queue vs Deque
- [ ] BlockingQueue basics

## 10.5 Map

- [ ] HashMap
- [ ] LinkedHashMap
- [ ] TreeMap
- [ ] Hashtable
- [ ] ConcurrentHashMap
- [ ] HashMap internal working
- [ ] Hashing and collision handling
- [ ] HashMap vs Hashtable
- [ ] HashMap vs ConcurrentHashMap
- [ ] Internal working of put() and get()
- [ ] Load factor and initial capacity
- [ ] equals() and hashCode() contract

## 10.6 Collections Utilities

- [ ] Collections utility class
- [ ] Arrays utility class
- [ ] Sorting collections
- [ ] Comparable vs Comparator
- [ ] Immutable collections
- [ ] List.of(), Set.of() and Map.of()
- [ ] Unmodifiable collections
- [ ] Stream.toList() vs Collectors.toList()

# 11. Generics

- [ ] Introduction to generics
- [ ] Generic classes
- [ ] Generic methods
- [ ] Generic interfaces
- [ ] Type parameters
- [ ] Bounded type parameters
- [ ] Multiple bounds
- [ ] Wildcards
- [ ] Upper bounded wildcards
- [ ] Lower bounded wildcards
- [ ] Unbounded wildcards
- [ ] PECS principle
- [ ] Type erasure
- [ ] Generic restrictions
- [ ] Raw types

# 12. Java 8+ Functional Programming

## 12.1 Lambda Expressions

- [ ] Introduction to functional programming
- [ ] Lambda expression syntax
- [ ] Lambda with parameters
- [ ] Lambda with multiple statements
- [ ] Lambda with return values
- [ ] Variable capture
- [ ] Effectively final variables
- [ ] Lambda vs anonymous inner class

## 12.2 Functional Interfaces

- [ ] Functional interface concept
- [ ] @FunctionalInterface annotation
- [ ] Predicate
- [ ] Function
- [ ] Consumer
- [ ] Supplier
- [ ] BiPredicate
- [ ] BiFunction
- [ ] BiConsumer
- [ ] UnaryOperator
- [ ] BinaryOperator

## 12.3 Method References

- [ ] Static method reference
- [ ] Instance method reference
- [ ] Arbitrary object method reference
- [ ] Constructor reference
- [ ] Method reference vs lambda

## 12.4 Stream API

- [ ] Introduction to Stream API
- [ ] Creating streams
- [ ] Stream pipeline
- [ ] Intermediate operations
- [ ] Terminal operations
- [ ] filter()
- [ ] map()
- [ ] flatMap()
- [ ] distinct()
- [ ] sorted()
- [ ] limit()
- [ ] skip()
- [ ] peek()
- [ ] reduce()
- [ ] collect()
- [ ] forEach()
- [ ] count()
- [ ] min() and max()
- [ ] findFirst() and findAny()
- [ ] anyMatch(), allMatch() and noneMatch()
- [ ] Collectors.toList()
- [ ] Collectors.toSet()
- [ ] Collectors.toMap()
- [ ] groupingBy()
- [ ] partitioningBy()
- [ ] Joining collector
- [ ] Stream.toList()
- [ ] Lazy evaluation
- [ ] Short-circuiting operations
- [ ] Parallel streams
- [ ] Stream vs Collection
- [ ] Primitive streams: IntStream, LongStream and DoubleStream

## 12.5 Optional

- [ ] Introduction to Optional
- [ ] Optional.of()
- [ ] Optional.ofNullable()
- [ ] Optional.empty()
- [ ] isPresent()
- [ ] ifPresent()
- [ ] orElse()
- [ ] orElseGet()
- [ ] orElseThrow()
- [ ] map() and flatMap()
- [ ] Best practices for Optional

# 13. Enums, Annotations and Reflection

## 13.1 Enums

- [ ] Introduction to enums
- [ ] Enum declaration
- [ ] Enum constructors
- [ ] Enum methods
- [ ] values() and valueOf()
- [ ] Enum with fields and methods
- [ ] Enum vs constants
- [ ] EnumSet and EnumMap

## 13.2 Annotations

- [ ] Introduction to annotations
- [ ] Built-in annotations
- [ ] @Override
- [ ] @Deprecated
- [ ] @SuppressWarnings
- [ ] @FunctionalInterface
- [ ] Custom annotations
- [ ] Annotation retention policies
- [ ] Annotation targets

## 13.3 Reflection

- [ ] Introduction to Reflection API
- [ ] Class class
- [ ] Getting class information
- [ ] Accessing methods and fields
- [ ] Invoking methods dynamically
- [ ] Reflection use cases
- [ ] Limitations of Reflection

# 14. File Handling and I/O

- [ ] Introduction to Java I/O
- [ ] File class
- [ ] Byte streams
- [ ] InputStream and OutputStream
- [ ] FileInputStream and FileOutputStream
- [ ] Character streams
- [ ] Reader and Writer
- [ ] FileReader and FileWriter
- [ ] BufferedReader and BufferedWriter
- [ ] PrintWriter
- [ ] Serialization
- [ ] Deserialization
- [ ] transient keyword
- [ ] serialVersionUID
- [ ] NIO basics
- [ ] Path and Paths
- [ ] Files utility class
- [ ] Reading and writing files
- [ ] try-with-resources

# 15. Multithreading and Concurrency

## 15.1 Thread Fundamentals

- [ ] Introduction to threads
- [ ] Process vs Thread
- [ ] Thread lifecycle
- [ ] Creating threads using Thread class
- [ ] Creating threads using Runnable
- [ ] Callable interface
- [ ] start() vs run()
- [ ] sleep()
- [ ] join()
- [ ] yield()
- [ ] Thread priorities
- [ ] Daemon threads
- [ ] Interrupting threads

## 15.2 Synchronization

- [ ] Race conditions
- [ ] Thread safety
- [ ] Synchronization
- [ ] Synchronized methods
- [ ] Synchronized blocks
- [ ] Static synchronization
- [ ] Locks
- [ ] ReentrantLock
- [ ] Deadlock
- [ ] Starvation
- [ ] Volatile keyword
- [ ] Atomic variables

## 15.3 Concurrency Utilities

- [ ] Executor framework
- [ ] ExecutorService
- [ ] Thread pools
- [ ] Future
- [ ] CompletableFuture
- [ ] CountDownLatch
- [ ] CyclicBarrier
- [ ] Semaphore
- [ ] Concurrent collections
- [ ] ConcurrentHashMap
- [ ] BlockingQueue

## 15.4 Modern Java Concurrency

- [ ] Java Memory Model
- [ ] Happens-before relationship
- [ ] Platform threads
- [ ] Virtual threads (Java 21)
- [ ] Thread.startVirtualThread()
- [ ] Thread.ofVirtual()
- [ ] Executors.newVirtualThreadPerTaskExecutor()
- [ ] Virtual threads vs platform threads
- [ ] Virtual thread use cases
- [ ] Virtual thread limitations

# 16. Modern Java Features: Java 8 to Java 21

## Java 8
- [ ] Lambda Expressions
- [ ] Functional Interfaces
- [ ] Stream API
- [ ] Method References
- [ ] Optional
- [ ] Default and Static Interface Methods
- [ ] Date-Time API

## Java 9
- [ ] Module System basics
- [ ] List.of(), Set.of() and Map.of()
- [ ] Private Interface Methods
- [ ] Stream takeWhile() and dropWhile()

## Java 10
- [ ] Local Variable Type Inference (var)

## Java 11
- [ ] String isBlank(), strip(), lines() and repeat()
- [ ] HTTP Client API
- [ ] Files.readString() and writeString()

## Java 14
- [ ] Switch Expressions
- [ ] Helpful NullPointerExceptions

## Java 15
- [ ] Text Blocks

## Java 16
- [ ] Records
- [ ] Pattern Matching for instanceof
- [ ] Stream.toList()

## Java 17
- [ ] Sealed Classes
- [ ] Strong Encapsulation
- [ ] Records and Pattern Matching recap

## Java 21
- [ ] Virtual Threads
- [ ] Record Patterns
- [ ] Pattern Matching for switch
- [ ] Sequenced Collections
- [ ] Preview features vs permanent features

## Java 25 
- [ ] Module Import Declarations
- [ ] Compact Source Files and Instance Main Methods (finalised)
- [ ] Flexible Constructor Bodies (finalised)
- [ ] Primitive Types in Patterns, instanceof and switch (preview)
- [ ] Scoped Values (finalised)
- [ ] Stable Values (preview)
- [ ] Structured Concurrency (preview)
- [ ] Key Derivation Function API
- [ ] JFR CPU-Time Profiling

# 17. JDBC and Database Fundamentals (Introduction)

Note: Detailed database connectivity and SQL will be covered in your Java development learning phase.

- [ ] Introduction to databases
- [ ] Relational databases
- [ ] SQL fundamentals
- [ ] Primary and foreign keys
- [ ] Database connectivity concepts
- [ ] JDBC architecture
- [ ] JDBC drivers
- [ ] Connection
- [ ] Statement and PreparedStatement
- [ ] ResultSet
- [ ] CRUD operations
- [ ] Transactions
- [ ] SQL injection and prevention

# 18. Coding Practice and Problem Solving

## Basic Programming

- [ ] Hello World
- [ ] Even or odd
- [ ] Positive, negative or zero
- [ ] Largest of three numbers
- [ ] Leap year
- [ ] Factorial
- [ ] Fibonacci series
- [ ] Prime number
- [ ] Palindrome number
- [ ] Armstrong number
- [ ] Reverse a number
- [ ] Sum of digits
- [ ] GCD and LCM
- [ ] Multiplication tables
- [ ] Pattern printing

## Arrays and Strings

- [ ] Find maximum and minimum
- [ ] Reverse an array
- [ ] Find duplicate elements
- [ ] Find missing number
- [ ] Find second-largest element
- [ ] Remove duplicates
- [ ] Rotate an array
- [ ] Two Sum
- [ ] Reverse a string
- [ ] String palindrome
- [ ] Anagram checking
- [ ] Character frequency
- [ ] First non-repeating character
- [ ] Reverse words in a sentence
- [ ] Longest substring without repeating characters

## OOP Practice

- [ ] Student management system
- [ ] Bank account system
- [ ] Employee management system
- [ ] Library management system
- [ ] Inheritance-based examples
- [ ] Interface-based examples
- [ ] Abstract class implementations

## Collections and Streams Practice

- [ ] Sort a list of integers
- [ ] Remove duplicates using Set
- [ ] Count word frequencies using HashMap
- [ ] Sort employees by salary
- [ ] Group employees by department
- [ ] Find maximum and minimum using Streams
- [ ] Filter and transform collections
- [ ] Find duplicate elements using Streams

# 19. Mini Projects

- [ ] Calculator application
- [ ] Student management system
- [ ] Bank account management system
- [ ] Library management system
- [ ] Employee management system
- [ ] Contact management application
- [ ] Console-based expense tracker
- [ ] File-based student record system

# 20. Interview and Assessment Preparation

- [ ] Java fundamentals MCQs
- [ ] Java operators and output-based questions
- [ ] Control flow MCQs
- [ ] Arrays and Strings questions
- [ ] OOP interview questions
- [ ] Constructor and inheritance questions
- [ ] Polymorphism and abstraction questions
- [ ] JVM and memory management questions
- [ ] Exception handling questions
- [ ] Collections Framework questions
- [ ] HashMap internal working
- [ ] equals() and hashCode() contract
- [ ] Generics questions
- [ ] Java 8 interview questions
- [ ] Stream API coding questions
- [ ] Multithreading interview questions
- [ ] Java 21 feature questions
- [ ] Output prediction questions
- [ ] Debugging questions
- [ ] Coding assessments
- [ ] Mock technical interviews

---

# Learning Completion Criteria

A topic should only be marked complete when:

- [ ] I understand the concept theoretically.
- [ ] I can explain the concept without referring to notes.
- [ ] I can write the implementation independently.
- [ ] I have completed relevant coding exercises.
- [ ] I understand common errors and edge cases.
- [ ] I can answer related interview questions.
- [ ] I have documented my learning in this repository.

# Development Standards

- Primary JDK: Java 21 LTS
- IDE: IntelliJ IDEA
- Build Tool: Maven (when required)
- Version Control: Git and GitHub
- Code Style: Standard Java naming conventions
- Documentation: README.md for every major topic
- Practice: Independently written programs and solutions

---

**Goal:** Become proficient in Java fundamentals and Core Java, with the technical foundation required to progress into JDBC, Spring Framework, Spring Boot and Java Backend Development.

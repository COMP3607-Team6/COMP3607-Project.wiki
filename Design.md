# Design Patterns Used

The following design patterns were implemented in the Automated Judge System Application:
  1) [Strategy Design Pattern](https://github.com/COMP3607-Team6/COMP3607-Project/wiki/Design#1strategy-design-pattern)
  2) [Observer Design Pattern](https://github.com/COMP3607-Team6/COMP3607-Project/wiki/Design#2observer-design-pattern)
  3) [Composite Design Pattern](https://github.com/COMP3607-Team6/COMP3607-Project/wiki/Design#3composite-design-pattern)


## 1)Strategy Design Pattern
Strategy is a behavioural design pattern that lets you define a family of algorithms, put each into a separate class, and make their objects interchangeable. The Strategy Design pattern is implemented for a subset of subclasses of the TestCase class (BasicTests) within the Automated Judge System Application. 

### Benefits:
-The Strategy Design pattern's ability to swap algorithms used inside the BasicTests class is the main benefit utilized in its implementation as TestCase subclasses that possess similar class bodies but execute different behaviours are grouped together which reduces the occurence of duplicate code in the application.

-The Strategy Design pattern's ability to isolate the implementation details of an algorithm from the code that uses it is also beneficial as it allows easy refactoring of BasicTest subclasses throughout the coding process.

-The Strategy Design pattern maintains Open/Closed Principle which allows new BasicTests to be introduced in the future without the need of changing the context of existing code.

### Strategy Structure
* Context - [BasicTests](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/BasicTests.java)
* Strategy - [BasicTestTypes(interface)](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/BasicTestTypes.java)
* Concrete Strategies - [NamingConventionBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/NamingConventionBasicTestType.java), [PublicBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/PublicBasicTestType.java), [ProtectedBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/ProtectedBasicTestType.java), [StaticBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/StaticBasicTestType.java), [FinalBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/FinalBasicTestType.java), [PrivateBasicTestType](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/PrivateBasicTestType.java).


![image](https://github.com/COMP3607-Team6/COMP3607-Project/assets/63888868/2eb0d180-06db-4a1f-83eb-a452b85ae1f7)


![image](https://github.com/COMP3607-Team6/COMP3607-Project/assets/63888868/e9d0f66e-df72-40db-acdf-47373d330b18)


Screenshots Showing Strategy Design Pattern implementation in the UML Class Diagram.

### [Link to API Documentation (Strategy Pattern)](https://comp3607-team6.github.io/COMP3607-Project/com/example/BasicTest/package-summary.html)


## 2)Observer Design Pattern
Observer is a behavioural design pattern that lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing. The Observer Pattern is used for the PDF generation component of the Automated Judge System Application where the generation of the individual Student PDF and the collated Class Marks PDF are handled by Concrete Observer classes StudentReport and ClassReport respectively. 
In this implementation of the Observer Design Pattern, the Observer is PDFReport interface, the Subject is AutomatedJudgeSystem and a special helper object PDFManager is delegated to managing the observers which reduces the responsibility of the AutomatedJudgeSystem class. When the test Suite is processed for a Student's assignment, the AutomatedJudgeSystem notifies PDFManager which then signals the Concrete Observers listening that an update to their respective PDF's is required using. When a student's assignment results are outputted to the PDF, the StudentReport closes its PDF and generates a new PDF upon the next update while ClassReport's PDF appends to the same PDF throughout the marking process of all assignments. When the last assignment is processed, the ClassReport is notified and it closes its PDF.

### Benefits:
-The main benefit of Observer is the dynamic modification of the PDF's upon the completion of tests for a Student assignment which allows updates to the PDFs as assignments are processed by the application.
- Open/Closed Principle is maintained with the Observer Pattern which allows easy implementation of more output formats such as (Excel Sheets) in future updates without modifying the existing code.

### Observer Structure
* Observer Interface - [PDFReport](https://comp3607-team6.github.io/COMP3607-Project/com/example/PDFReport.html)
* Subject - [AutomatedJudgeSystem](https://comp3607-team6.github.io/COMP3607-Project/com/example/AutomatedJudgeSystem.html) 
* Helper Subject Class - [PDFManager](https://comp3607-team6.github.io/COMP3607-Project/com/example/PDFManager.html)
* Concrete Observer 1 - [StudentReport](https://comp3607-team6.github.io/COMP3607-Project/com/example/StudentReport.html)
* Concrete Observer 2 - [ClassReport](https://comp3607-team6.github.io/COMP3607-Project/com/example/ClassReport.html)

![image](https://github.com/COMP3607-Team6/COMP3607-Project/assets/97924722/40021077-1768-455e-bf37-9e96ae639d59)

Screenshots Showing Observer Design Pattern implementation in the UML Class Diagram.

## 3)Composite Design Pattern
Composite is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects. This pattern was used to read individual files and folders from a zip folder containing student assignment submissions. This allowed for the individual objects (files) and composition of objects (folders) to be treated the same when extracting and saving information. This facilitated the extraction of .java files from the student submission. Next, the student's java files could then be run against test suites and a grade given. 

###Composite Design Pattern Structure
#### Component : [ZipComponent.java](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/ZipFileEntries/ZipComponent.java)
#### Composite : [ZipFileComposite.java](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/ZipFileEntries/ZipFileComposite.java)
#### Leaf : [ZipEntryLeaf.java](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/ZipFileEntries/ZipEntryLeaf.java)

### Benefits
- Uniformity : The system was able to ignore the differences between files and folders and read a student's submission

- Simplicity : Since files and folders are treated uniformly, the client code does not need to worry about whether it is reading a file or folder

- Flexibility : This design pattern makes it easy to add new types of components such as new file type or folder 

![image](https://github.com/COMP3607-Team6/COMP3607-Project/assets/98034572/84d03678-6603-4d43-a58a-23243f43390a)

### [Link to API Documentation (Composite Pattern)](https://comp3607-team6.github.io/COMP3607-Project/com/example/ZipFileEntries/package-summary.html)

<Class Diagram Inserted here>



# Conformance to **SOLID Principles**

The SOLID principles are a set of five design principles in object-oriented programming intended to make software designs more understandable, flexible, and maintainable. Each principle focuses on a specific aspect of software design, and adhering to these principles helps in producing loosely coupled, modular, and scalable code.

The SOLID acronym stands for:

1)**Single Responsibility Principle (SRP):** This principle states that a class should have only one reason to change, meaning it should have only one job or responsibility. It encourages a class to encapsulate a single functionality or a single aspect of the system. This is maintained throughout the codebase where the most apparent examples of this are in the TestCase dependencies where each concrete class that extends TestCase is assigned to one type of test to be used for evaluating the assignment.

An example of a class exhibiting this can be found at [SubClassTests.java](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/HierarchyTests/SubClassTest.java)

2)**Open/Closed Principle (OCP)**: The Open/Closed Principle emphasizes that classes should be open for extension but closed for modification. This means that the behaviour of a class can be extended without modifying its source code, allowing for new functionality to be added without altering existing code. This Principle is maintained throughout the codebase where the more apparent examples are the snippets of code for the Strategy. Observer and Composite design Patterns.

An example of classes exhibiting this can be found at: 
-  [Strategy Interface](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/BasicTestTypes.java)
-  [Strategy Concrete Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/FinalBasicTestType.java)
-  [Strategy Concrete Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BasicTest/FinalBasicTestType.java)

3)**Liskov Substitution Principle (LSP):** According to the Liskov Substitution Principle, objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program. In other words, derived classes should be substitutable for their base classes without altering the desirable properties of the program.

An example of classes exhibiting this can be found at:
- [Super Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/TestCase.java)
- [Sub Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/HierarchyTests/SubTypeTest.java)

4)**Interface Segregation Principle (ISP):** The Interface Segregation Principle suggests that clients should not be forced to depend on interfaces they do not use. It promotes creating smaller, specific interfaces rather than having one large, general-purpose interface, thus avoiding the problem of "fat" interfaces. This is most apparent in the TestCase abstract class where more specific abstract classes are used to refine Testcase to HierarchyTest, BasicTest and Behaviour Test. Abstract Classes are used over Interfaces due to method implementations being used throughout all subclasses of TestCase.

An example exhibiting this behavior can be found at:

- [TestCase Abstract Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/TestCase.java)
- [BehaviourTest Child Abstract Class](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/BehaviourTests/BehaviourTest.java)


5)**Dependency Inversion Principle (DIP):** The Dependency Inversion Principle advocates that high-level modules should not depend on low-level modules; both should depend on abstractions. Additionally, it promotes that abstractions should not depend on details but rather the other way around. Dependency Inversion is most apparent between AutomatedJudgeSystem and all Concrete Subclasses of TestCase where the abstract class TestCase acts as the abstraction between the high-Level software component (AutomatedJudgeSystem) and the lower-level Software Components (all Concrete Subclasses of TestCase) e.g. ClassBasicTest, SubClassTest, MethodValueTest etc.

An example exhibiting this behavior can be found at:
- [Automated Judge System - High Level Component](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/AutomatedJudgeSystem.java)

- [Test Case - Abstraction](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/TestCase.java)

- [SubClassTest - Lower Level Component](https://github.com/COMP3607-Team6/COMP3607-Project/blob/main/src/main/java/com/example/HierarchyTests/SubTypeTest.java)

***

# Class Diagram
Link to Class Diagram Workspace: https://drive.google.com/file/d/1-O7WGF457ivF-xm20EQC6pPsxwckZlNH/view?usp=sharing

<<Insert Completed Image>>

***

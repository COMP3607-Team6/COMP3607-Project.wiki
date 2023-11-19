# Design Patterns Used

The following design patterns were implemented in the Automated Judge System Application:
  1) Strategy Design Pattern
  2) Observer Design Pattern
  3) Composite Design Pattern


## 1)Strategy Design Pattern
Strategy is a behavioural design pattern that lets you define a family of algorithms, put each into a separate class, and make their objects interchangeable. The Strategy Design pattern is implemented for a subset of subclasses of the TestCase class (BasicTests) within the Automated Judge System Application. 

### Benefits:
-The Strategy Design pattern's ability to swap algorithms used inside the BasicTests class is the main benefit utilized in its implementation as TestCase subclasses that possess similar class bodies but execute different behaviours are grouped together which reduces the occurence of duplicate code in the application.

-The Strategy Design pattern's ability to isolate the implementation details of an algorithm from the code that uses it is also beneficial as it allows easy refactoring of BasicTest subclasses throughout the coding process.

-The Strategy Design pattern maintains Open/Closed Principle which allows new BasicTests to be introduced in the future without the need of changing the context of existing code.

![image](https://github.com/COMP3607-Team6/COMP3607-Project/assets/63888868/6891da4f-45a0-4c4c-8e93-f0c1a8a6c929)

Screenshot Showing Observer Design Pattern implementation in the UML Class Diagram.

<<Annotated descriptions of code snippets or links to API methods, classes, fields to be added>>

## 2)Observer Design Pattern
Observer is a behavioural design pattern that lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing. The Observer Pattern is used for the PDF generation component of the Automated Judge System Application where the generation of the individual Student PDF and the collated Class Marks PDF are handled by Concrete Observer classes StudentReport and ClassReport respectively. 
In this implementation of the Observer Design Pattern, the Observer is PDFReport interface, the Subject is AutomatedJudgeSystem and a special helper object PDFManager is delegated to managing the observers which reduces the responsibility of the AutomatedJudgeSystem class. When the test Suite is processed for a Student's assignment, the AutomatedJudgeSystem notifies PDFManager which then signals the Concrete Observers listening that an update to their respective PDF's is required using. When a student's assignment results are outputted to the PDF, the StudentReport closes its PDF and generates a new PDF upon the next update while ClassReport's PDF appends to the same PDF throughout the marking process of all assignments. When the last assignment is processed, the ClassReport is notified and it closes its PDF.

### Benefits:
-The main benefit of Observer is the dynamic modification of the PDF's upon the completion of tests for a Student assignment which allows updates to the PDFs as assignments are processed by the application.
- Open/Closed Principle is maintained with the Observer Pattern which allows easy implementation of more output formats such as (Excel Sheets) in future updates without modifying the existing code. 
***


<<Class DGM snippet and Annotated descriptions of code snippets or links to API methods, classes, fields to be added>>

## 3)Composite Design Pattern
Composite is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects.

<<TO BE COMPLETED>>

### Benefits:
<<TO BE COMPLETED>>


<<Class DGM snippet and Annotated descriptions of code snippets or links to API methods, classes, fields to be added>>

## Conformance to **SOLID Principles**

***

## Class Diagram
Link to Class Diagram Workspace: https://drive.google.com/file/d/1-O7WGF457ivF-xm20EQC6pPsxwckZlNH/view?usp=sharing

<<Insert Completed Image>>

***

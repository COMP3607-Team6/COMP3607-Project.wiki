# Welcome to the Team6 COMP3607 Automated Judge System Project Wiki!

***


## Team Members
 + Allyssa Sampath [Github Link](https://github.com/Allyy02)
 + Avinash Roopnarine
 + Jared Heeralal [Github Link](https://github.com/Jus-Jar)
 + Kimberly Moses
 + Malakai Frank
 + Victor Solano

*** 

## Project Scope

### PROJECT BOUNDARIES
*  The system will only test assignments written in the JAVA programming language.
*  The system will only process zipped files, and the file size should not exceed 50MB.
*  The system will only process a maximum of 12 java class files per assignment
 submission.
*  The system will evaluate assignments based on the following criteria:
 class/method/attribute naming conventions and types, behavior and functionality of
 methods, expected abstractions and inheritance hierarchies
*  The system restricts individual assignment testing to 5 minutes, terminates testing if it
 exceeds this time, and assigns a score based on passed test cases.
*  The system will accept a folder with multiple zipped files but only one will be processed
 at a time.
*  Lecturers can specify a naming convention for submitted zipped files. Any files not
 adhering to the naming convention is subject to a penalty of 3 points.
*  The system will offer a GUI for lecturers to input assignment specifications via a form,
 and generate test suites based on the form response.
*  The system assigns a score for each assignment submission based on a rubric specified by
 the course lecturer.
*  The system will generate a PDF for each submission, which includes the test cases passed
 and failed. It will also include relevant feedback. Any flags raised such as if the system
 encountered a runtime error will be mentioned.

###  CONCRETE SOFTWARE DELIVERABLES
*  Software prototype to demonstrate the functionality of the system.
*  Github code repository link
*  Code documentation utilizing Github project wiki pages

###  PROJECT CONSTRAINTS
*  The system is designed for a single course, Object Oriented Programming I
*  Classes must be in separate files, and the file must be named the same as the class name.
* Classes not adhering to this format will be considered missing and the student will not
 receive any points for them.
*  The system can only process simple java projects. The system cannot process any java
 projects that utilize any build or automation tools.

###   DEVELOPMENT ASSUMPTIONS
*  Assumes file size submitted will not crash the system
*  PDF reports are readable by humans
*  The device which uploads the assignments has enough storage to save the PDF reports
 generated
*  The system assumes that submitted code is not intentionally malicious or harmful
*  It is assumed that assignments are meant to be completed individually
*  While the system assumes adherence to assignment specifications, it may not handle
 extreme variations or unconventional approaches to assignments effectively
*  The system assumes that zipped files will use standard compression formats and will not
 handle other formats eg 7-zip
*  It is assumed that the lecturer will download a folder of the zipped files from
 myeLearning and provide the system with the folder’s file path through the required form
###  EXPECTED OUTCOMES
*  The system evaluates assignments efficiently and consistently applies evaluation criteria
 and grading rubrics, reducing grading subjectivity.
*  The system generates meaningful and transparent feedback such as test cases passed,
 pointing out specific errors and overall grade.
*  The system saves time by assessing/grading assignments within a shorter time frame.
*  The system offers flexibility for lecturers to customize grading criteria, rubrics and
 assessment parameters

***

## Project Purpose

+ The purpose of this project is to design and implement an **Automated Judge System** that can assess and assign a mark based on a specified mark scheme to Object-Oriented I Programming programming assignments written in JAVA programming language course at UWISTA. 


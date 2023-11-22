## Major Requirements

### 1. GUI
An easy-to-use Graphical User Interface to enter test specifications for an assignment.

### 2. File Handling 
A process to extract Java files from multiple zipped student assignment submissions Folders stored in a zip Folder. Ensure error handling for invalid or corrupted files.

### 3. Java File Evaluation
Create a system to evaluate Java files based on assignment specifications.
Check for adherence to naming conventions, class/method/attribute naming, types, behaviour, and expected abstraction/inheritance hierarchies.
Define specific tests for each evaluation criteria.

### 4. Report Generation
Generate a neatly formatted PDF report for each submission. Create a Class PDF which contains the results of all student submissions.
Student PDF consists of student information, test names with a list of tests passed/failed along with descriptive feedback for failed tests.
The Student PDF report is saved using the student ID and Name, as the student's Java files.

### 5. Scoring and Rubric Evaluation
Marks are assigned to test cases by the user of the application and are added to a student's total upon passing the test cases created.
Implement a system to calculate an overall score for each submission based on the assignment rubric.
Print a breakdown of marks per test for each class in the submission.

### 6. Test Suite
Develop a comprehensive test suite for evaluating the system's performance.
Include unit tests for each function/module to ensure they perform as expected.

### 7. Scalability
Ensure the solution is scalable to handle a large number of submissions efficiently.
Optimize code for performance where possible to reduce processing time.
Documentation and Comments

### 8. Error Handling and Logging
Implement robust error handling mechanisms to handle unexpected scenarios gracefully.
Include logging functionalities to record and track system activities for troubleshooting purposes.
***

## Use Cases
The Major Use Cases of the Automated Judge System Application:
1) Input Test Specification
2) Execute Test Processing
3) View Submissions

### Use Case 1:
* Use Case: Input Test Specification
* Actors: Lecturer
* Type: Primary
* Description: 
The lecturer runs AutomatedJudgeSystem.java and opens up the GUI Interface. The user Enters Assignment Specification information and selects a Zip Folder containing the Zipped Student Assignment Files. The lecturer clicks the Add Assignment Specification Button to save the information and select the Next button to move on to the next Section. The Lecturer enters the Classes, method and attributes they wish to test in the form fields and select the add button to save each component. The lecturer selects the Next button which presents the Lecturer with a variety of tests that can be performed on the Class Structures ( methods, class, attributes). The Lecturer selects the checkboxes for the relevant tests they wish to perform and select the Add Tests button to save the test and the next button to move on to the next page. The Lecturer selects the structures they want to test for every test type and click the save button to save the test. If they wish to remove a test the Clear Test button can be clicked. The next Button is clicked to move on to the final page.  





### Use Case 2:
* Use Case: Execute Test Processing
* Actors: Lecturer
* Type: Primary
* Description:
The lecturer clicks on Run Tests button. Test Suite data entered by the Lecturer is obtained from the data fields and used to Create Tests. The extracted Unzipped Assignment is read and the Tests are executed for the Unzipped assignment. The Student PDF Report is generated for the student Assignment File and an entry is appended to the Class PDF report. The Student PDF report is added to the original submission zipped folder. Another Student submission is extracted and this process is repeated for all student assignment documents. After all assignments are processed from the Zip file, the Class PDF report is saved and stored in the original Zip Folder containing student assignment submissions. A notification is sent to the Lecturer when the Tests are finished and the File Location is shown to the Lecturer.


### Use Case 3:
* Use Case: View Submissions
* Actors: Lecturer
* Type: Primary
* Description:
The Lecturer selects the Open Folder button where they can view graded submissions / ungraded submissions (if files fail the naming convention) along with the Class PDF Report.





***

## Target Students

+ Object-Oriented Programming I (Comp 2603) lecturers at UWISTA
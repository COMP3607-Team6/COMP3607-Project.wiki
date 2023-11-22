## Major Requirements

***

## Use Cases
The Major Use Cases of the Automated Judge System Application:
1) Input Test Specification
2) Execute Test Processing
3) View Submissions

Use Case 1:
* Use Case: Input Test Specification
* Actors: Lecturer
* Type: Primary
* Description: 
The lecturer runs AutomatedJudgeSystem.java and opens up the GUI Interface. The user Enters Assignment Specification information and selects a Zip Folder containing the Zipped Student Assignment Files. The lecturer clicks the Add Assignment Specification Button to save the information and select the Next button to move on to the next Section. The Lecturer enters the Classes, method and attributes they wish to test in the form fields and select the add button to save each component. The lecturer selects the Next button which presents the Lecturer with a variety of tests that can be performed on the Class Structures ( methods, class, attributes). The Lecturer selects the checkboxes for the relevant tests they wish to perform and select the Add Tests button to save the test and the next button to move on to the next page. The Lecturer selects the structures they want to test for every test type and click the save button to save the test. If they wish to remove a test the Clear Test button can be clicked. The next Button is clicked to move on to the final page.  





Use Case 2:
* Use Case: Execute Test Processing
* Actors: Lecturer
* Type: Primary
* Description:
Lecturer clicks on Run Tests button. Test Suite data entered by the Lecturer is obtained from the data fields and used to Create Tests. The extracted Unzipped Assignment is read and the Tests are executed for the Unzipped assignment.


Use Case 3:
* Use Case: View Submissions
* Actors: Lecturer/Marker
* Type: Primary
* Description:
Upon the successful execution of the test for a file, Two PDFs will be updated where, a dedicated student PDF will be created for each student along with an updated entry to a collated Mark sheet. When all assignments are processed, the collated PDF is closed, and the Lecturer is prompted that the Grading process is finished.





***

## Target Students

+ Object-Oriented Programming I (Comp 2603) lecturers at UWISTA
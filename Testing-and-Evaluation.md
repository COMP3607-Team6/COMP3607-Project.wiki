# Test Cases and Suites
This document shows the types of tests that can be executed by the Automated Judge System for testing Student Assignments along with the Constructors for each test class.

## 1)Naming Convention Test (testType must be equal to “name”)

Description: This test ensures that the tested code adheres to the naming convention specified by the test suite.

ClassBasicTest(int allocatedMarks,String className, String testType) - checks to see if a class with that name exist.

MethodBasicTest(int allocatedMarks,String className, String methodName,String testType) - checks to see if a method with that name exists in a specific class

AttributeBasicTest(int allocatedMarks,String className, String attributeName,String testType) -Check if an attribute exists in a specific class.


## 2) Hierarchy Test

Description: This test accepts a class and check the type of relationship it shares with a parent class.

SubClassTest(String subClass, String superClass, int allocatedMarks) - Accepts name of subclass and superclass and checks for extends relationship.

SubTypeTest(String subClass, String superClass, int allocatedMarks) - Accepts name of subclass and superclass and checks for inheritance relationship.


## 3)AccessorTypeTest(testType keywords:  private/public/protected)

Description: This test is used to validate the proper use of access modifiers within components of code.

ClassBasicTest(int allocatedMarks,String className, String testType)

MethodBasicTest(int allocatedMarks,String className, String methodName,String testType)

AttributeBasicTest(int allocatedMarks,String className, String attributeName,String testType) 


## 4)ValueTest 

Description: This test compares the actual result of a method/attribute with an expected result to ensure that components work properly.

MethodValueTest(String methodName, String className, int allocatedMarks, ArrayList<Object> paras, Object expectedValue) - NB: for the paras, get the type of each parameter so to be casted 

AttributeValueTest(String attributeName, String className, int allocatedMarks, Object value)     

## 5)TypeTest 

Description: This test validates if the actual type of components corresponds with the expected type.

ClassTypeTest(String className, int allocatedMarks, String classType) -Checks if class is concrete/abstract/interface. classType is a string keyword that is used to determine what type of test is being used.

MethodTypeTest(int allocated marks, String className, String methodName, Object expected value)
expected value is the return type that the method 

AttributeTypeTest(int allocated marks, String className, String attributeName, Object expected value)
expectedValue is the type of the attribute.

## 6)Final Test (testType must be equal to “final”)

Description: This test checks if the final keyword is used in a component of code.

ClassBasicTest(int allocatedMarks,String className, String testType)

MethodBasicTest(int allocatedMarks,String className, String methodName,String testType)

AttributeBasicTest(int allocatedMarks,String className, String attributeName,String testType)


## 7)Static Test (testType must be equal to “static”)

Description: This test checks if the static keyword is used in a code component.

ClassBasicTest(int allocatedMarks,String className, String testType)

MethodBasicTest(int allocatedMarks,String className, String methodName,String testType)

AttributeBasicTest(int allocatedMarks,String className, String attributeName,String testType)


***

## Demo Video Link
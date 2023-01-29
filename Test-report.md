
&emsp; Testability definition, in simple terms, is the scope of the ease/difficulty with which a system or software artifact can be tested. These artifacts include software modules, Unified Modeling Language models, requirements documents, and applications. Testability enables easy assessment and determining the overall efforts required to perform testing activities on the software, covering test duration, number of test cases, and scenarios. So, it’s an essential characteristic that should be considered at the planning and organizing testing stage.

&emsp; The good functioning of our project is essential because it represents an automation of repetitive processes, automation that has the aim of reducing execution time and above all eliminating human error.

&emsp; The possible existence of some operating errors would lead to major problems, more precisely to the incomplete or defective solving of the tasks, something that is being tried to be eliminated (we want to eliminate human error). 
Thus testing becomes one of the most important quality attributes in our project. That's why we want the testing to be done as efficiently as possible (we want to do it as organized and as quickly as possible).

##  Test strategy description:

###  Create tests that cover your app​:

&emsp; **1.** For testing more complex modules (workflows) we created unit tests (testing in which human error could have intervened, so that the errors are not noticed):

![image](https://user-images.githubusercontent.com/72489382/215321683-7eb8873b-3962-41c5-b758-5b36440d11fd.png)

&emsp; **2.** For certain modules and functionalities we performed manual testing(make sure every point of the acceptance criteria is completed):

&emsp;    **a) The functionality that allows an employee to complete a practice certificate** for the faculty was manually tested (the existence of the practice form was tested, the fact that the form respects the format was tested and the appearance of the link to the form in the email with information was checked):

**Practice certificate form:**

![image](https://user-images.githubusercontent.com/72489382/215321828-f39903aa-d045-4f8e-911e-3a711e832309.png)
![image](https://user-images.githubusercontent.com/72489382/215321839-635fbf57-7fa6-45b7-898c-384145d2ecd3.png)
![image](https://user-images.githubusercontent.com/72489382/215321844-61aa20a8-1a7e-4ec7-bed8-336eadc2f05a.png)

**The email received as a replay(contains the link to practice form):**

![image](https://user-images.githubusercontent.com/72489382/215321949-d555a85c-3556-4ad0-b80c-56bb5130cbf2.png)

&emsp;    **b) The email that triggered the robot was manually checked:**

![image](https://user-images.githubusercontent.com/72489382/215322137-388b09fc-fc46-49e7-8084-2b7ec52cbb4d.png)

&emsp;    **c) The received email contains username and password to desired plaforms was manually checked:**

![image](https://user-images.githubusercontent.com/72489382/215322262-6f7fe010-56ed-468b-b0e5-ecc7942b467c.png)

&emsp;    **d) Also we manually checked that the employee can see in the received emails that different accounts have been created for him:**

![image](https://user-images.githubusercontent.com/72489382/215322277-d8803f5a-635a-46a8-bfd2-ae7f88fdd0c5.png)

&emsp;    **e) We manually checked that accounts was created:**

![image](https://user-images.githubusercontent.com/72489382/215322309-5253c5c7-2948-4bc0-8d21-e9271819e3d3.png)
![image](https://user-images.githubusercontent.com/72489382/215322320-db54429f-6901-4fba-b39a-c50ef2255c77.png)


&emsp; **3.** For integration testing we performed manual tests: We have manually tested the fact that if the email contains errors, the employee receives an email back informing him about the error(for example, if the email does not contain a pdf document attached, the employee will receive an email notifying him about this)

![image](https://user-images.githubusercontent.com/72489382/215322467-f2c50857-c490-4846-9489-54a883c25998.png)




### Trace the non-functional requirements to (unit / integration) tests that validate the requirement​: 

&emsp; To verify non-functional requirements, we performed manual testing:

&emsp;    **1. Performance:** We checked manually that the robot performed the tasks in the required time and that the tasks were correctly solved.

&emsp;    **2. Security:** We manually tested the fact that the robot detects ok emails from outside the organization, looking at the email sent by it as a reply.

&emsp;    **3. Compatibility:** This was tested manually by running the project on multiple computers with Windows operating system.

&emsp;    **4. Regulatory:** This has been tested both manually and automatically (we checked that the data is processed correctly).

&emsp;    **5. Reliability:** The correctness of solving the tasks was checked both manually and automatically, and the speed of solving was tested manually (we compared the execution time with that of a human).

&emsp;    **6. Usability:** We tested this manually (we started the robot to see that it works without user intervention).

&emsp;    **7. Availability:** We checked this manually by starting the robot and letting it run for a long time.
  
&emsp;    **8. Integrity:** This has been tested both manually and automatically (we checked that the data is processed correctly and without being modified in the documents from which they were extracted).


### Test that cannot be created:

&emsp;     We cannot verify the appearance of advertisements on the elearning sites where the robot creates accounts for new employees - the appearance of advertisements could lead to the incorrect operation of the robot, they may cover elements of interest to the robot (for example buttons).

### Trace functional requirements to test scenarios that validate the implementation​:

&emsp;     Functional requirements were tested automatically( check **table 1**).

### Automated and manual test procedures:

&emsp;     -Description of the automatic test procedure: each unit test sets some input data, calls the module (workflow) it tests, and then checks the result obtained by the module using the data it initially gave as input.

&emsp;     -Example of where the manual test procedure was applied:  was made to verify that the robot interacted without problems with various external dependencies (eg a google form) and to verify that certain temporary data (eg the password for an account created for the employee on an elearning platform) arrived intact at the destination.

### Report on the security concerns that you have addressed in your implementation​:

&emsp;    -Our robot stores the credentials in assets in the orchestrator.

&emsp;     -On github, our pipeline uses encrypted secrets.

### Report on the environments covered by your application:​

&emsp;     The project was created and tested to work as an application for an HR department.

### Relevant metric for our application:

&emsp;     A relevant metric for our project is time duration: the robot manages to complete the tasks in approximately 4 minutes (more efficient than a person).


##  Description of how automatic tests work(**table 1**):
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-454c6dc0-7fff-0659-a471-0aab8af9d29f"><div dir="ltr" style="margin-left:0pt;" align="left">

Test Case Type | Test name | Description | Test step | Expected Result | Status 
-- | -- | -- | -- | -- | -- 
Functionality | GetFormResponses | Check if the last row of the PracticeForm Sheet contains the test data | Assign data for  all the form fields & click the submit button | Last row of the PracticeForm Sheet contains the data provided | Pass 
Functionality | FillPracticeCertificate | Verifiy the existence of the file with the name given in test data (path variable) | Assign data to path variable and email argument | File exists with the given name | Pass 
Functionality | AssignMentor | Check if the given mentor for an employee is equal to the one provided in the test data and that the mentor becomes unavailable | Assign emails to employeeEmail and expectedMentor variables  | Employee has the  mentor provided in test data and the mentor is unavailable  | Pass 
Functionality | CheckContract | Verify the errorCode: if errorCode = 0 => contract is correctly completed; if errorCode = 4 => contract is incomplete | Assign an email and a path for the email and pdf variables | Given a completed pdf => errorCode = 0; Given an incomplete pdf => errorCode = 4 | Pass 
Functionality | CreateAccountsForEmployee | Verify the existence of the confirmation emails from  Codecademy and Coursera (checks the inbox for the given email) | Assign data to email, lastName and firstName variables | The given email receives the confirmation email from both platforms | Pass 
Functionality | GetUsefulLinks | Verify if the output string is null or white space | Store the output string in a variable | The output string shouldn’t be null or white space | Pass 
Functionality | SendEmail | Check if the email with the test data is sent (checks the inbox for the given email) | Assign data to email address, subject and the text message variables  | The given email receives the email with the test data | Pass 

</div><br /></b><!--EndFragment-->
</body>
</html>

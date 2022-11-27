1.  [**HIGH**] As a new employee I want to receive basic information about my new job.  
**Acceptance criteria:**  
	- email needs to be sent by HR within less than 1 day
	- mail received on same address as the one used when initially requested
	- basic info: info about their team (manager/mentor name), useful links, course suggestion corresponding to their role 

&emsp; &ensp; **Dependencies:** 5, 6, 2

2.  [**HIGH**] As a HR member I want to automate sending emails to new employees.  
**Acceptance criteria:**
	- email address used should be the HR hiring process one 
	- credentials for the HR email address should be saved in a secure space (UiPath asset)  
	- email addresses of new employees should be taken from the excel file 
 
&emsp; &ensp; **Dependencies:** none

3.  [**HIGH**] As a HR member I want to automate checking information from received email: sender address, attachments, date.  
**Acceptance criteria:**
	- emails will be taken into consideration only if they are sent to a special HR email address (available just for the hiring process)
	- credentials for the HR email address should be saved in a secure space (UiPath asset)
	- sender of the email must be a fresh employee (check if their address appears in the excel file); if not, an informative email will be sent back to the initial sender
	- if the date of the email is outside the hiring process period, the email will be ignored
	- if the email comes from a valid employee but it doesn't contain any attachments, an informative email will be sent back to the initial sender  

&emsp; &ensp; **Dependencies:** none
 
4.  [**HIGH**] As a HR member I want to automate checking the following information completed in a contract sent by a new employee: signature, name, address, dates in the document, etc.  
**Acceptance criteria:**
	- contract must be in digital form (no scanned document)
	- contract sent shouldn't be modified in term of structure (the template should be sent by the HR team in advance, the employees should only complete it with their personal information and sign it)
	- signature must be digital (no photo of signature added)
	- if the contract is not is not filled in correctly  an informative email is sent back to the initial sender  

&emsp; &ensp; **Dependencies:** 3

5.  [**HIGH**] As a HR member I want to automate assigning a mentor to a new employee.  
**Acceptance criteria:**
	- excel has a sheet with all employees and specific work-related information
	- excel has a sheet with mentor volunteers
	- mentor has to have similar position as their mentee  

&emsp; &ensp; **Dependencies:** none

6.  [**HIGH**] As a HR member I want to automate composing e-mails for new employees with basic information such as: info about their team (manager/mentor name), useful links, course suggestion corresponding to their role.  
**Acceptance criteria:**
	- acceptance criteria from user story no. 4 needs to be respected
	- useful links should be taken from the excel file
	- manager has already been assigned by hiring team  

&emsp; &ensp; **Dependencies:** 5

7.  [**MEDIUM**] As a new employee I want to get access to learning platforms (information via email).  
**Acceptance criteria:**
	- email needs to be sent by HR within less than 1 day
	- working account
	- password will be transmitted via email in order to be changed by the new employee  

&emsp; &ensp; **Dependencies:** 2, 8

8.  [**MEDIUM**] As a HR member I want to automate creating accounts on learning platforms to a new employee.  
**Acceptance criteria:**
	- learning platforms are taken from the excel file
	- email addresses of new employees should be taken from the excel file  
	- each account is created with a random password  

&emsp; &ensp; **Dependencies:** 4

9.  [**LOW**] As a new student employee I want to be able to request a completed practice certificate.  
**Acceptance criteria:**
	- already existing form with the following fields: full name, id, address, University, faculty, degree type, year of study
	- mail with basic info also contains link to form  

&emsp; &ensp; **Dependencies:** none

10. [**LOW**] As a HR member I want to automate receiving requests on a form.  
**Acceptance criteria:**
	- the form must be available (the robot have access to answers of the form) at the moment of automation
	- all mandatory fields must be completed
	- the data from the form should be saved in a separated excel sheet
	- the employees that complete the form must be marked in the excel  

&emsp; &ensp; **Dependencies**: 9

11. [**LOW**] As a HR member I want to automate filling up a practice certificate document with specific information about a new employee.
Practice certificate contains data like: employee name, manager name, University name, faculty and degree, personal info (id, address), skills obtained.  
**Acceptance criteria:**
	- the practice certificate template should be the same for everyone (the template is created by the HR team)
	- the practice certificate should be in digital form (completed with Adobe Acrobat)
	- the color of the information completed should be black
	- the practice certificate should be saved as a pdf file  

&emsp; &ensp; **Dependencies:** 10
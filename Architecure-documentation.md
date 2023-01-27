          
##  Availability
 
&emsp; In our project, availability is an important quality attribute, since we aim to design a solution that removes human error and can be at least as reliable as a HR employee, so that the new employees are not negatively affected. Our unattended robot is triggered at every minute, so downtime for this kind of robot is minimum.
 
&emsp; **Tactics**, divided in 3 main categories:
1. Detect fault:   
a. Timestamp: we use logs to track the behavior of our robot, so that it is well known at any point what workflow it is running and if any error or exception occurred, as well as other relevant information for the tracking.   
2.  Recover from faults:  
a. Exception handling: we have designed some ‘try-catch’ blocks to handle exceptions that could happen in special situation, for example: we want to access a column that doesn’t exist in an Excel file or we try to process a non existent employee. Additionally, RE Framework does a good job in controlling the exceptions overall.  
b. Retry: we used activities such as Retry Scope to make sure the robot is having a desired behavior even in cases of temporary failure, for example when getting the transaction data.    
3. Prevent faults:  
a. Exception prevention: we thought of various situations and designed the process accordingly (e.g. using  activities such as Check App State, Element Exists), as well as configuring the static UI selectors (deleted ids and similar fields that could change from a run to another)  
b. Transactions: are integrated in the Robotic Enterprise Framework  
 
**Patterns:**  
&emsp; We designed our robot using the Robotic Enterprise Framework that ‘increases’ the availability of the project, by handling the exceptions without human interaction and managing transactions, so that the robot has less chances of sudden failure. In addition, this framework has the capability to re-initialize the applications, and overall to ease the developer’s work.


### Simple diagram:
![image](https://user-images.githubusercontent.com/40547787/213558486-e3a17750-4303-4e5e-8fc1-5dbfb86d3fae.png)


### Detailed diagram:
![image](https://user-images.githubusercontent.com/40547787/213558675-bd5d21a6-163e-4198-9455-52593e20540b.png)
![image](https://user-images.githubusercontent.com/40547787/213558833-c8c7c4e9-8947-49d3-8dbd-c1b67fe4cf5f.png)


## Interoperability

&emsp; Interoperability is an important quality attribute for our project because our robot exchanges date with other systems which would normally be used by HR employees in order to do the same tasks more efficiently.
For example, our robot interoperates with the following:
    * * Excel – for saving important information about the new employees and retrieving it whenever necessary
    * * Adobe Acrobat – to complete pdf files needed by the employees
    * * Google Chrome – to interact with online platform which are useful for the new employees

&esmp; ***Tactics***, divided in 2 categories:
1. Locate
a. Discover service: We use the appropriate attributes to locate each service depending on its type and the RPA activities we use. For example, we locate the services by: path (pdf), name (web browser), server and port (email).
2. Manage interface
a. Orchestrate: Our robot accomplishes complex task by interacting with multiple systems in a particular order. For example, in order to complete a pdf file requested by completing a form, the robot uses Chrome to get the form responses, Excel to read the data which will be written and Adobe Acrobat to actually complete the file. Complex interactions are split in multiple workflows, each responsible for interoperating with a certain service.
b. Tailor interfaces:  The robot interacts can interact with a system in more than one way depending on the task it needs to accomplish and the employee for which it was triggered. The common components of the interactions are usually extracted in a different workflow.

**Patterns**:
&emsp; __Mediator__:  When the robot must interact with more than one system in order to accomplish a task, each interaction is extracted in a different workflow which are invoked by the workflow responsible for solving the task. The workflows have fewer dependencies and can be reused whenever needed.

### Simple diagram:
![image](https://user-images.githubusercontent.com/79357282/215175526-a75f2dd4-0236-4ee7-bfc0-c4b0f4d0fefa.png)

### Detailed diagram:
![image](https://user-images.githubusercontent.com/79357282/215175796-e076f128-c600-4a6b-a122-15279b850a82.png)



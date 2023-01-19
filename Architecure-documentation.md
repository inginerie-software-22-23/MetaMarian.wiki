          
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


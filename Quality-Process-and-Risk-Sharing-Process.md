First the quality process is summarized below, followed by the risk sharing process for the bugs found.

**Quality Process**  

1. Every software development project will have a parallel regression test automation project that is also crowdsourced. A test automation SPOC will take care of reusing any UI automation or web automation library.
2. Unfortunately we cannot effectively crowdsource review, testing and debugging activities. This is because we cannot completely trust the crowd. Simply put, 'which crowd member will perfectly review the review, perfectly test the testing, and perfectly debug errors in the debugging'? It may take forever for the crowd to produce a defect-free project, because they would lack the motivational levels and skills of the SPOCs. Left to the crowd, the quality could either improve very slowly or could even 'go round in circles'.
3. The Requirements Validation SPOC amongst other activities, also validates the use case tasks in the task tracking system. This SPOC checks that they are correct and complete against the root requirements. If they are not, then this SPOC investigates starting from the root requirements, and files a defect against the task that is seen to have issues. 
4. Defects are conveyed by mail and/or SMS to the crowd member whose task has the defect. If a web application forms the significant interface between the crowd and the governing body, then a list of open defects for the crowd member is accessible from the web application as well. The Crowd Interaction SPOC comes further into the picture to communicate with the crowd member and fix the defect.
5. There must be a Troubleshooting SPOC defined for the project. This role could be filled by one or more people, based on need. The Troubleshooting SPOC will periodically run the regression test automation project. 
6. The Troubleshooting SPOC will investigate to find whether any bug reported by the test automation suite is in the automation code. He/she executes the same test case manually and checks whether it passes. Based on the test result, the Troubleshooting SPOC analyzes forward either from the use case task or test automation case, to find the defect. He/she files a defect against the descendant task that is seen to have issues. If none of the tasks are seen to have issues, the manual testing SPOC works with the programming language SPOCs and the third-party software reuse SPOCs to check whether these SPOCs have caused any errors. 

**Risk Sharing Process**  

The Collaborate process reduces the project's financial risks for the customer and the crowdsourcing vendor. It does so by sharing the financial risks caused by incorrect or incomplete work with the crowd members. This risk-sharing is done via a security deposit process and a penalty process. Most people will still continue to earn well. So they will agree to the risk sharing process.

The risk sharing process is as follows:

1. None of the crowd members are paid until the testing SPOC has done the testing and customer has reviewed and accepted the software.
2. Crowd members need to pay the cost of the task that they have either delayed or split incorrectly. Otherwise customer would suffer financial loss due to delays and the project may fail or be scrapped.
3. ‘Delay’ is from the time a task assignment mail is sent to the crowd member. If a task has a bug or enhancement request filed against it, delay is counted from time of emailing the bug or change request to the crowd member. 24 hours are given for task breakdown, correction or enhancement.
4. If member fails to completely split the task undertaken in time or to address a bug report, then he/she has to pay up the cost of the micro-task. For this purpose, the crowdsourcing vendor can be expected to demand a security deposit before assigning a task.
5. If a crowd member changes task description in a task, then he/she loses micro-task compensation in a fraction that corresponds to the amount of text change in the description.
6. The penalty collected for a bug is redistributed back equally to those crowd members who had to change their task descriptions because of the bug. 
7. The manual testing SPOC is additionally compensated, based on the amount of tasks they needed to trace to find the bug. The compensation of all the crowd members is reduced equally to fund this compensation.

Note: Above is just one of many possible systems of penalties. Other systems could be proposed to the crowd members. However, any alternate penalty system devised will probably need to insure the customer to a good extent, on the financial risk. It is not feasible for customer and crowdsourcing vendor to bear financial risk beyond a certain point. 

Harsh and unacceptable though it may seem, any commercial, closed-source crowdsourcing model needs to pass on to the extent needed, the financial risk of delayed and buggy work to the crowd. This point needs to be explained well to the crowd members in order for any crowdsourced model to succeed.
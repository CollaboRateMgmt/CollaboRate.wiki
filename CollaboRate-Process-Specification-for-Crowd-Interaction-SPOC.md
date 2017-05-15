Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [Your Contributions and their Measurement](#your-contributions-and-their-measurement)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Services Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Crowd Interaction SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

To fit/enjoy the job description/process mentioned further below on this page, we expect the following interests, beliefs and abilities from you:

1. You are able and willing to do a quick validation of task breakdowns for 'duplicate tasks' and 'duplicate logic'. In duplicate tasks, as evident from the task summary, there should be a difference between the child tasks. By 'duplicate logic', the task should be broken down such that it is not a breakdown having same logic, but that operates on different data. You also need to quickly inspect the differences between the parent task and child task description (as highlighted by a diff tool) to check for any malicious intent. This is where you get to use your intelligence. The rest of the expectations described below, are highly administrative in nature. We expect you to automate or help automate these in a short span of time.

2. You are experienced at responding to a huge number of emails. You also have enough practice using the task tracking system that will be used by the project. You are able to navigate and update the task tracking system efficiently. You are also good at tools such as Excel, for performing simple financial accounting and calculations.

3. You share the following common goals with the other SPOCs:  
  a. Make the customer successful.  
  b. Provide good and easy work to the crowd.  
  c. Automate yourself out of this type of work. Become another type of SPOC or become part of the crowd.   

4. You understand the [benefits of the CollaboRate process for your organization, and for the crowd members](https://github.com/CollaboRateMgmt/CollaboRate/blob/master/README.md#benefits-for-it-services-companies-and-their-employees).

5. You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure). 

6. You are able to set up various rules in your mail client, to filter incoming emails into different folders of your inbox based on the text in their subject line.

7. You pride yourself on making negligible manual errors, even when dealing with hundreds of emails and updates to/from the task tracking system.

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  

1. For security reasons as well as to keep things simple, we don't directly expose the crowd to the task tracking system.

2. The crowd may not follow the needed conventions for subject lines of the emails that they send. A human has to read the email subject lines, then the body and then respond appropriately.

# **The Process**  

1. You will send the [announcement mail](Content-of-Project-Start-Announcement-Mail) to the crowd when the project starts.

2. You will receive emails from crowd members, with details of their bank accounts to which payments must be made. Subject of these emails will be 'bank account details'. You will update a 'financial xls' with these details.

3. You will receive emails from the crowd requesting for work, with subject 'request for next microtask'. For every microtask that a crowd member wants to work on, you must receive a separate email. 

4. You will examine the financial status of the crowd member that is maintained in the financial xls, before you respond to the email. You may send a reply that the safety deposit is insufficient and further safety deposit needs to be made, or that the crowd member has not specified the details of the bank account into which his/her payments need to be made.  

   If the safety deposit was enough, you will wait until any code modularization activity that is being done by the codebase reuse SPOC, is over. Then send an email to the crowd member, with the details of the problem statement (task). Send the most recently created task that has a go-ahead given to be crowdsourced. Doing this will reduce the chance of duplicate tasks differing only in data rather than logic, from being created. In the task tracking system, note the time the email was sent, as well as the email id of the crowd member assigned to the task. Ensure that the task id is in the subject. In case of closed source projects, you may need to refer to the output of some tool that provides a task id that is as unrelated as possible, to the previous task ids worked on by the crowd member. Also you will change the status of the task to 'assigned'. You will set an alarm with the deadline for this task id, to go off in the next 24 hours.

6. The crowd member will do the work breakdown and mail you back, pasting the CollaboRate tool's output as the reply. Based on the output, you will do a minimum validation of the breakdown, that it should not be a 'duplicate task' or a 'duplicate logic' work breakdown. It is expected that this validation will be very fast as compared to the time needed by the crowd member to break down the task. You also need to quickly inspect the differences between the parent task and child task description (as highlighted by a diff tool) to check for any malicious intent, including something that does not fit the project goal, unwanted value-additions etc.   
   You will then create two new child tasks in the task tracking system. You will cancel the alarm mentioned in the previous point. If however the work breakdown provided by the crowd member is invalid at your sanity check level itself, you need to update the financial xls and confiscate the security deposit for this task. Accordingly update the task tracking system and mark this task again as unassigned. 

7. If the crowd member does not respond within the next 24 hours, the alarm will go off. Dismiss it and in your excel sheet for the financials, deduct the cost of 1 microtask from the security deposit.

8. Enhancement requests will take the form of modified descriptions of the task that the crowd member broke down, with the changes (additions and deletions) highlighted as appropriate. You may want to maintain an email template to provide the further fixed data and standard notes/reminders mentioned below: 
You will send the changed description to the crowd member assigned to the task, with a mention of whether the changed description is due to an enhancement or a defect fix. The crowd member should already be aware that he/she will be paid extra in order to redo the work breakdown. However the crowd member should note that the extra pay may not be much, in case it comes out of the penalty imposed onto the person who created the ancestor task. Again if the crowd member does not redo the breakdown, the 24-hour penalty applies. 

9. If a bug was found in a crowd member's task, he/she will get to know about it via email from a troubleshooting SPOC. The troubleshooting SPOC may keep you in the loop as you may have the sole access to the financials xls. 

10. If crowd members acknowledge bugs reported, they are expected to fix them in 24 hours. Else they have to respond in 24 hours, explaining why they think that the bug is invalid. If the troubleshooting SPOC does not agree to the crowd member's plea that the bug is invalid, and also you do not find any alternate acceptable change in their task, you must confiscate the deposit for this microtask by updating the financials xls. As mentioned earlier, an escalation and grievance redressal mechanism will be in place should the crowd members choose to plead their case at a higher level. You will be informed in case you need to return the confiscated deposit.

11. If the crow member found something incorrect, unclear or incomplete in the description of the task assigned to him/her, she or he is supposed to bring it at once to your notice with subject '#taskid - issue in task description'. You may ask a troubleshooting SPOC to investigate this further if needed. However if the crowd member's concern is not valid, then you must confiscate the entire deposit amount for the microtask.

[Back to Contents](#contents)

# **Your Contributions and their Measurement**  

|Contribution|Measurement|
|-----|------|
|Sending and responding to emails|You will be paid based on the number of emails you wrote and read.|

[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create tools that will automatically update the financials xls/database and the task tracking system, based on the subject lines of the emails received and also their content.
- Create tools to automatically generate and send emails, in response to emails received.
- Better still, create (or help create) a web application, that can be used instead of (or in addition to) email-based communication.
- Eventually only the design review and general crowd query handling part of this job description will remain after process automation

[Back to Contents](#contents)
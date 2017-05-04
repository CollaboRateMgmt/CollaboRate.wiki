Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [How are your Contributions Measured?](#how-are-your-contributions-measured)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Service Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Crowd Interaction SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

- You are experienced at responding to a huge number of emails. You have enough practice using the task tracking system that will be used by the project. 
- You share the following common goals with the other SPOCs:
  - Make the customer successful.
  - Provide good and easy work to the crowd.
  - Automate yourself out of this type of work. Become another type of SPOC or become part of the crowd.  
- You understand the benefits of the CollaboRate process for your organization, and for the crowd members.
- You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure). 
- You are able to set up various rules in your mail client, to filter incoming emails into different folders of your inbox based on the text in their subject line. 
- You pride yourself on making negligible manual errors, even when dealing with hundreds of emails.

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  
- For security reasons as well as to keep things simple, we don't directly expose the crowd to the task tracking system.
- The crowd may not follow the needed conventions for subject lines of the emails that they send. A human has to read the email subject lines, then the body and then respond appropriately.

# **The Process**  

1. You will send the announcement mail to the crowd when the project starts, mentioning the following details:
- Goal of the project, OR it will state that the project goal is confidential for business reasons, but promise that its goal is noble and ethical, and that the goal will be revealed by a particular date.
- Rate of compensation per microtask in regional currency of the crowd members (say, INR 19.17 etc.)
- Expected duration of project completion.
- How to deposit the safety deposit, that allows crowd members to be assigned work. The safety deposit will be equal to the compensation per microtask, multiplied by the number of microtasks that the crowd member wants to 'buy'.
- How the crowd member can ask for refund of unused safety deposit before the project is completed. Note that excess safety deposit is automatically refunded along with your earnings at the end of the project.
- How a crowd member can request a task to be allocated to him/her for breakdown.
- How to specify the details of the bank account into which a crowd member wishes to receive payments.
- Legal stuff (jurisdiction, grievance redressal mechanisms).

3. Send an email to the specified email address with details of your bank account to which payments must be made. Subject should be 'bank account details'.

4. You will receive emails from the crowd requesting for work, with subject 'request for next microtask'. For every microtask a crowd member wants to work on, you must receive a separate email. 

5. You will examine the financial status of the crowd member that is maintained in some xls, before you respond to the email. You may send a reply that the safety deposit is insufficient and further safety deposit needs to be made, or that the crowd member has not specified the details of the bank account into which his/her payments need to be made. If the safety deposit was enough, you will send an email to the crowd member, with the details of the problem statement (task). In the task tracking system, note the time the email was sent, as well as the email id of the crowd member assigned to the task. Ensure that the task id is in the subject. In case of closed source projects you may need to refer to the output of some tool that tells a task id that is as unrelated as possible, to the previous task ids worked on by the crowd member. Also you will change the status of the task to 'assigned'. You will set an alarm with the deadline for this task id, to go off in the next 24 hours.

6. The crowd member will do the work breakdown and mail you back, pasting the CollaboRate tool's output as the reply. Based on the output, you will create two new child tasks in the task tracking system. You will cancel the alarm mentioned in the previous point.

7. If the crowd member does not respond within the next 24 hours, the alarm will go off. Dismiss it and in your excel sheet for the financials, deduct the cost of 1 microtask from the security deposit.

8. Enhancement requests will take the form of modified descriptions of the task that the crowd member broke down, with the changes (additions and deletions) highlighted as appropriate. You will send the changed description to the crowd member assigned to the task. You will inform the crowd member that he/she will be paid extra in order to redo the work breakdown. However the crowd member should note that the extra pay may not be much as it will come out of the penalty imposed onto the person who created the ancestor task. Again if the crowd member does not redo the breakdown, the 24-hour penalty applies. 

9. If a bug was found in a crowd member's task, he/she will get to know about it via email from a troubleshooting SPOC. The troubleshooting SPOC may keep you in the loop as you may have the sole access to the financials xls. 

10. If crowd members acknowledge bugs reported, they are expected to fix them in 24 hours. Else they have to respond in 24 hours, explaining why they think that the bug is invalid. If the troubleshooting SPOC does not agree to the crowd member's plea that the bug is invalid and also you do not find any alternate acceptable change in their task, you must confiscate the deposit for this microtask by updating the financials xls. As mentioned earlier, an escalation and grievance redressal mechanism will be in place should the crowd members choose to plead their case at a higher level. You will be informed in case you need to return the confiscated deposit.

11. If the crow member found something incorrect, unclear or incomplete in the description of the task assigned to him/her, she or he is supposed to bring it at once to your notice with subject '#taskid - issue in task description'. You may ask a troubleshooting SPOC to investigate this further if needed. However if the crowd member's concern is not valid, then you must confiscate the entire deposit amount for the microtask.

[Back to Contents](#contents)

# **How are your Contributions Measured?**  

You will be paid based on the number of emails you wrote and read.
[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create tools that will automatically update the financials xls/database and the task tracking system, based on the subject lines of the emails received and also their content.
- Create tools to automatically generate and send emails, in response to emails received.

[Back to Contents](#contents)
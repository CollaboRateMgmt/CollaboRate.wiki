Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [How are your Contributions Measured?](#how-are-your-contributions-measured)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Expected Reader of this Page**  

You are part of an IT Service Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Crowd Interaction SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

- You are experienced at responding to a huge number of emails. You have enough practice using the task tracking system that will be used by the project. 
- You share the following common goals with the other SPOCs:
  - Make the customer successful.
  - Provide good and easy work to the crowd.
  - Automate yourself out of this type of work. Become another type of SPOC or become part of the crowd.  
- You understand the benefits of the CollaboRate process for your organization the crowd members.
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


2. Deposit the safety deposit by following the process mentioned in the email/SMS received.

3. Send an email to the specified email address with details of your bank account to which payments must be made. Subject should be 'bank account details'.

4. Send an email to requesting for work, to the email address specified. For every microtask you want to work on, you must send a separate email. Subject should be 'request for next microtask'.

5. You may receive a reply that your safety deposit is insufficient and further safety deposit needs to be made, or that you have not specified the details of your bank account into which payments need to be made. If the safety deposit was enough, you will receive an email from a crowd interaction SPOC, with the details of the problem statement (task). A deadline of 24 hours in which to solve the task, starts from the time the email was sent back by the crowd interaction SPOC. This deadline is more than sufficient as a task could take less than a minute to solve once you get used to it.

6. This task is to be broken into 2 child tasks. You can break down the task in any way you find suitable. You could break it into 2 approximately equal parts (we will term this as 'apple cutting'). Or, you could break it into a very small part and a part that is almost as large as the parent task (we will term this as 'onion-peeling'). You need to use the [CollaboRate tool](https://sohrabsaran.github.io/CollaboRate/CollaboRate.html) to break down the task. Reply to the original email received, pasting the tool's output as the reply. 

7. You may now proceed to work on other microtasks. However note that enhancement requests can come in at any time for your task. These also carry a 24-hour deadline. Some enhancement requests will actually be changes due to bug fixes to ancestor tasks. 

8. Enhancement requests will take the form of modified descriptions of the task that you broke down, with the changes (additions and deletions) highlighted as appropriate. You will be paid extra in order to modify your task. However note that the extra pay may not be much as it will come out of the penalty imposed onto the person who created the ancestor task. 

9. The penalty for defects in task descriptions is kept proportional to the percentage of the task description changed to fix the defect. Note that if an additional penalty proportional to the percentage of change in all the descendant tasks was imposed, crowd members such as you may find the price of mistakes too high for comfort. They may end up paying the cost of multiple microtasks, rather than just the cost of the 1 microtask that they did not do correctly. So to this extent, we go easy on crowd members who make mistakes and spread the quality risk among the crowd members. 

10. If a bug was found in your task, you will get to know about it via email from a troubleshooting SPOC. Note that the CollaboRate process does not crowdsource testing and debugging for reasons of security in closed-source projects. Even in open source projects, with a large crowd, the quality of the project would either improve very slowly or could actually go back and forth in circles. Further there will be duplicate effort in open source projects as multiple crowd members may try to debug at the same time, the issue that is holding up the project completion. 

11. If you acknowledge the bug reported, you are expected to make the change to your task in 24 hours else you have to respond in 24 hours explaining why you think that the bug is invalid. If the troubleshooting SPOC does not agree to your plea that the bug is invalid and also do not find any alternate acceptable change in your task, they can confiscate the deposit you made for this microtask. As mentioned earlier, an escalation and grievance redressal mechanism will be in place should you choose to plead your case at a higher level. Note that if something is incorrect or unclear in the assigned task, you can pass this bug into the child tasks you create, as long as that bug does not affect the way you choose to break down the assigned task. 

12. If you found something incorrect, unclear or incomplete in the description of the task assigned to you, bring it at once to the notice of the crowd interaction SPOC with subject '#taskid - issue in task description', even if the issue does not prevent you from breaking down the task and passing the issue to one of the child tasks. However if your concern is not valid, then you forfeit the entire deposit amount for the microtask.

[Back to Contents](#contents)

# **How are your Contributions Measured?**  

You will be paid for this initial requirement validation and task breakdown, regardless of whether the project is further executed. The number of microtasks executed for this initial work breakdown can be considered as the greater of the following two values:
- the size in characters of the initial requirement document given by the customer, divided by 2000.
- the number of initial tasks/problem statements created to crowdsource.

[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create tools to translate tables into text.
- Create tools to try and split a large word document, into separate problem statements. WARNING: This is very challenging to automate!

[Back to Contents](#contents)
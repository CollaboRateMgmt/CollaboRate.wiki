Parent Pages:  
- [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)
- [Project Governing Body](https://github.com/CollaboRateMgmt/CollaboRate/wiki/Project-Governing-Body)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [Your Contributions and their Measurement](#your-contributions-and-their-measurement)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Services Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT services company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Requirement Validation SPOC".

Or, you are the customer, who is using the CollaboRate process in 'crowd computing' mode. As the customer, you will yourself perform the work mentioned below.

[Back to Contents](#contents)

# **What We Expect from You**

To fit/enjoy the job description/process mentioned further below on this page, we expect the following interests, beliefs and abilities from you:

1. You are experienced at requirement analysis and validation. 

2. You share the following common goals with the other SPOCs:  
  a. Make the customer successful.  
  b Provide good and easy work to the crowd.  
  c. Persist and gain experience in this line of work. Suggest refinements to the CollaboRate process.  
  d. Eventually, you would love to automate yourself out of this type of work. You will contribute your automation tools and ideas to the CollaboRate project, to benefit the community. You will become another type of SPOC, or become part of the crowd.  

3. You understand the [benefits of the CollaboRate process for your organization and your employees](https://github.com/CollaboRateMgmt/CollaboRate#benefits-for-it-services-companies-and-their-employees).  

4. You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure).  

5. You are able to break down requirements into multiple requirements, that have a pure text format.  

6. You are able to validate that a list of use cases given to you, are necessary and sufficient to cover the project requirements. 

[Back to Contents](#contents)

# **The Process**  

1. You will gather the requirements from the customer, and freeze them against an estimation.
2. You will create a single consolidated requirement document and get the sign-off from the customer.
3. You will validate that the requirements are not contradictory, and are clear.
4. You will perform the following operations on a copy of this document:  
  a. Consolidation of artistic and look&feel related things, into a separate document. This is to be handed over to the code reuse SPOC(s) and the programming language SPOC.  
  b. Conversion of tabular information to sentences.  
  c. Conversion of images and diagrams to sentences.   
  d. Break large text into small independent texts. Each text should not be more than 2000 characters. To do this, you can paste sentences that explain the terms used, before the sentence to make independent.  
5. Enter the small independent texts as the initial tasks in the task tracking system. 
6. To be on the safe side, ask the customer to review the initial tasks.
7. Be prepared to modify the initial tasks in case enhancements come in from customer, or in case the requirements were found not to be valid.
8. You will create a tool or manually check that a particular initial task has all its descendant branches gone past the 'simple use case' level. A simple use case is one that involves only a single event such as 'application start', 'button click' etc. You will validate that these use cases are necessary and sufficient to cover the requirement. If not, then you will raise a defect and assign to the Troubleshooting SPOC. The troubleshooting SPOC will go forward from the initial requirement to find which descendant task has the issue, that is causing the unwanted, incorrect or missing use case. Accordingly, a defect will be filed by the Troubleshooting SPOC. The crowd members will fix the defect. Details of how the crowd members fix the defect and the penalty they pay for the defect found, is given in the [process specification for crowd members](https://github.com/CollaboRateMgmt/CollaboRate/wiki/CollaboRate-Process-for-Crowd-Members).

[Back to Contents](#contents)

# **Your Contributions and their Measurement**  

|Contribution|Measurement|
|------------|-----------|
|Requirement gathering from customer.|Time-based. Ideally, should submit evidence of emails and verbal interaction time|
|Conversion of gathered requirements, into initial tasks to be crowdsourced.|The number of microtasks executed for this initial work breakdown can be considered as the greater of the following two values:<br><ul><li>the size in characters of the initial requirement document given by the customer, divided by 2000.</li><li>the number of initial tasks/problem statements created to crowdsource.</li></ul>|
|Requirement validation.|Based on percentage change needed in the text of the initial task.|
|Use case validation.|Based on number of use cases + number of requirements|
|Modification of initial tasks to be crowdsourced, as per enhancement requests or change requests made by the customer.|Based on percentage change needed in the text of the initial task.|

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  

1. It is too risky to let a large crowd interact directly with the customer for requirement gathering and clarification.
2. A single requirement document in unedited form with images and tables etc. will be too confusing for the crowd to break into 2 parts. Such a document may also contain statements that are not relevant to the work that needs to be done by the crowd.
3. Detection of missing, incorrect or unwanted use cases, is a validation type of activity. If we crowdsource this, then who will validate the validations? The Requirements Validation SPOC validates the list of use cases, to prevent issues from being found by the customer.

[Back to Contents](#contents)

# **How you could Automate your Work**  
1. Create tools to translate tables into text.
2. Create tools to try and split a large word document, into separate problem statements. WARNING: This could be very challenging to automate! This may require 'Human Intelligence' and a good amount of Natural Language Processing.
3. Create tools that attempt using word analysis to help validate whether some part of a requirement text is not covered by any use case, and vice versa.

[Back to Contents](#contents)
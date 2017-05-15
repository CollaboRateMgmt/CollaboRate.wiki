Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [Your Contributions and their Measurement](#your-contributions-and-their-measurement)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Services Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Test Automation SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

To fit/enjoy the job description/process mentioned further below on this page, we expect the following interests, beliefs and abilities from you:

1. You have expertise in a particular test automation language and/or in its built-in libraries that are usually distributed as part of the runtime library of the language.

2. You are able to convert 'simple use case' descriptions into test automation requirements. You are able to set up automated regression testing for the project.  

3. You share the following common goals with the other SPOCs:  
  a. Make the customer successful.  
  b Provide good and easy work to the crowd.  
  c. Persist and gain experience in this line of work. Suggest refinements to the CollaboRate process.  
  d. Eventually, you would love to automate yourself out of this type of work. You will contribute your automation tools and ideas to the CollaboRate project, to benefit the community. You will become another type of SPOC, or become part of the crowd.  

4. You understand the [benefits of the CollaboRate process for your organization, and for the crowd members](https://github.com/CollaboRateMgmt/CollaboRate/blob/master/README.md#benefits-for-it-services-companies-and-their-employees).

5. You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure). 

6. You are able and willing to perform some manual testing, in order to determine whether the test automation is free of bugs, or is falsely reporting success and failures. You do the internal manual acceptance testing, before the Project Governing body releases the codebase (along with database of the task tracking system) to the customer.

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  

1. We can crowdsource test automation development, that will greatly reduce the need for manual testing. But we need someone trustworthy who will do the internal acceptance testing.

2. We free the SPOC from having to perform review and rework, for possibly incorrect and unoptimal use of the test automation programming language and its builtin libraries by the crowd. Reviewing and getting the crowd to rework the usage of a framework or library may be more time-consuming than the SPOC directly reusing the code himself.

# **The Process**  
1. You will have a list of tasks to review that are of type 'simple use case' tasks. 
2. Once you have reviewed a task and if needed, acted on it, mark it as reviewed for your library by adding a comment. 
3. Create a test case task out of the simple use case task and assign for crowdsourcing.
4. Like the ['3rd-party library reuse SPOC'](CollaboRate-Process-Specification-for-Third-Party-Software-Reuse-SPOC), you will be on the lookout for opportunities to use the builtin functions of your automation programming language and automation.
5. Once the task tracking system indicates that development of a 'simple use case' and its corresponding test automation is complete, run the 'simple use case' once manually and then if needed log a defect. If the use case runs correctly and the test automation is failing, file defect against the test automation accordingly.
6. In case a use case changes, you need to repeat the above-mentioned step again, only note that you may need to first change the test case description first and once the system informs that the test automation changes are complete, then do the testing.

[Back to Contents](#contents)

# **Your Contributions and their Measurement**  

|Contribution|Measurement|
|-----|------|
|'Automated Test' task creation|You will be paid based on the number of 'automated test' tasks created.|
|Manual testing|Number of times you had to execute a test case manually.|
|Bugs filed|As per the number of bugs filed.|

[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create tools that will automatically create and update 'automated test' tasks based on creation/changes to corresponding 'simple use case' tasks. 
- The appropriate parts of the test automation suite should run automatically due to any changes or any use cases/test automation whose development has completed, and email the results to all the concerned SPOCs.
- Automate filing of defects based on the output of the test automation run and based on things like has the test automation SPOC previous passed the use case/automated test, and whether the use case description has changed since then etc.

[Back to Contents](#contents)
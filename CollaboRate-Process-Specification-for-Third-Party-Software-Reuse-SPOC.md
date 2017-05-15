Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [Your Contributions and their Measurement](#your-contributions-and-their-measurement)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Services Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Third-Party-Software Reuse SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

To fit/enjoy the job description/process mentioned further below on this page, we expect the following interests, beliefs and abilities from you:

1. You have expertise in a particular software library or framework. This will probably be a popular open source library or framework.

2. You do not care much about business logic. But you are able to quickly scan problem statements (<= 2000 characters) and their summaries (<= 150 characters) in order to identify opportunities for reusing your software library. Further you are able to discuss with the codebase reuse SPOC and identify parameters present in the existing code, that can be passed to the function to reuse. If no such parameter is present, you are able to create a description of the parameter that your function needs, by understanding the overall context of the task and the project.  

3. You share the following common goals with the other SPOCs:  
  a. Make the customer successful.  
  b Provide good and easy work to the crowd.  
  c. Persist and gain experience in this line of work. Suggest refinements to the CollaboRate process.  
  d. Eventually, you would love to automate yourself out of this type of work. You will contribute your automation tools and ideas to the CollaboRate project, to benefit the community. You will become another type of SPOC, or become part of the crowd.  

4. You understand the [benefits of the CollaboRate process for your organization, and for the crowd members](https://github.com/CollaboRateMgmt/CollaboRate/blob/master/README.md#benefits-for-it-services-companies-and-their-employees).

5. You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure). 

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  

1. Not crowdsourcing this, eliminates knowledge barrier to crowd participation. We ensure proper and high code reuse by 'third-party software reuse' SPOC, who is an expert in the library that has to be reused. 

2. We free the SPOC from having to perform review and rework, for possibly incorrect use of the library by the crowd. Reviewing and getting the crowd to rework the usage of a framework or library may be more time-consuming than the SPOC directly reusing the code himself.

# **The Process**  
1. You will have a list of tasks to review for potential reuse of your library. 
2. Once you have reviewed a task and if needed, acted on it, mark it as reviewed for your library by adding a comment. 
3. If a task is found where your library can be reused:  
   a. Discuss with the Codebase Reuse SPOC for any global variables available that can be passed as parameters to this function.
   b. Update the codebase or if autogeneration of code is implemented, the task tracking system, with the exact call that needs to be made to this function.
   c. If needed, create child tasks for any parameter that needs to be passed to the function, but which may not be available as a local variable. This may need understanding of the context of the task and the overall project context.

[Back to Contents](#contents)

# **Your Contributions and their Measurement**  

|Contribution|Measurement|
|-----|------|
|Scanning tasks|You will be paid based on the number of tasks you scanned.|
|Using your library|Based on the number of code steps you saved. You will ideally have access to the source code of your library. You will be able to present and justify the steps of code in the source code of your library for the particular function reused. Each function of your library that is used is counted only once. Code that is common to multiple functions of the library is not double-counted.|

[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create tools that will scan task summaries and descriptions for certain keywords or phrases.
- Create wrappers around the library that allow it to fit in better with the CollaboRate style of code (parameterless functions).

[Back to Contents](#contents)
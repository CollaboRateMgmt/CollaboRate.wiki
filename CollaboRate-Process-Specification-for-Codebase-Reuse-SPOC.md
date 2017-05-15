Parent Page: [CollaboRate Process for IT Services Companies](CollaboRate-Process-for-IT-Services-Companies)

# **Contents**  
- [Who Should Read this Page](#who-should-read-this-page)
- [What We Expect From You](#what-we-expect-from-you)
- [Why can't this work be Crowdsourced?](#why-cant-this-work-be-crowdsourced)
- [The Process](#the-process)
- [Your Contributions and their Measurement](#your-contributions-and-their-measurement)
- [How you could Automate your Work](#how-you-could-automate-your-work)

# **Who Should Read this Page**  

You are part of an IT Services Company, hereafter also called the Crowdsourcing Vendor, who will execute a software project for a customer. A large crowd of people is available - either the employees of your large IT service company, and/or a pool of individuals who have registered themselves on your website. They are ready to start work at short notice. You are part of a team of SPOCs (Single Point of Contacts) who will help the crowd to work to the maximum possible extent on the project. The role currently assigned to you is "Project Codebase Reuse SPOC".

[Back to Contents](#contents)

# **What We Expect from You**

To fit/enjoy the job description/process mentioned further below on this page, we expect the following interests, beliefs and abilities from you:

1. You greatly enjoy the work of shrinking the total steps of code in a codebase, to the minimum possible value. You have a good memory and good architecture skills that allow to have a very good control over the entire codebase. If you do not keep the steps of code in the code base as small as possible and you do not see opportunities to reuse code quickly enough, you will cause the customer financial loss. Hence this is a position of very specialized work, and of high responsibility.

2. You do not care much about business logic. But you are able to quickly scan problem statements (<= 2000 characters) and their summaries (<= 150 characters) in order to identify opportunities for reusing the existing codebase. You are able to take up tasks and break them down yourself in order for the steps of code to be shrunk. Where possible, you can create new tasks to calculate certain global variables, based on the overall context of the task and the project. 

3. You share the following common goals with the other SPOCs:  
  a. Make the customer successful.  
  b Provide good and easy work to the crowd.  
  c. Persist and gain experience in this line of work. Suggest refinements to the CollaboRate process.  
  d. Eventually, you would love to automate yourself out of this type of work. You will contribute your automation tools and ideas to the CollaboRate project, to benefit the community. You will become another type of SPOC, or become part of the crowd.  

4. You understand the [benefits of the CollaboRate process for your organization, and for the crowd members](https://github.com/CollaboRateMgmt/CollaboRate/blob/master/README.md#benefits-for-it-services-companies-and-their-employees).

5. You understand the concept of [work breakdown](https://en.wikipedia.org/wiki/Work_breakdown_structure). 

[Back to Contents](#contents)

# **Why can't this work be Crowdsourced?**  

1. Not crowdsourcing this, eliminates knowledge barrier to crowd participation about what is the functionality that is already available in the codebase and should be reused. It also eliminates security barrier to participation in case of closed-source projects. We ensure proper and high code reuse, by having a single controlling and coordinating person for the entire project codebase.

# **The Process**  
1. You will have a list of tasks to review for potential reuse of the codebase. 
2. Once you have reviewed a task and if needed, acted on it, mark it as reviewed from your side, by adding a comment. 
3. If a task is found where the codebase can be reused:  
   a. Check for any global variables available that need to be set before calling this function. Accordingly create a child task to set these variables. This may need understanding of the context of the task and the overall project context.
   b. Update the codebase or if autogeneration of code is implemented, the task tracking system, with the exact call that needs to be made to the function that will be reused.
4. Apart from the tasks to review, you also scan the code to identify any locations where code logic can be made common and so the overall steps of code in the codebase, can be reduced.
5. You will modify existing tasks/functions if needed, to make them 'accept' global variables as parameters, so that existing tasks/functions can be 'softcoded' in order to be reused by new tasks/functions.

[Back to Contents](#contents)

# **Your Contributions and their Measurement**  

|Contribution|Measurement|
|-----|------|
|Scanning tasks|You will be paid based on the number of tasks you scanned.|
|Task breakdowns|You will also be paid based on the number of task breakdowns you did, in order to reuse the codebase.|
|Task changes|You will also be paid based on the percentages of changes that you had to make to tasks, in order to reuse the codebase.|
|Shrink the number of steps in the generated code|This is an error-correction activity needed to reduce the cost to the customer, and provide the best possible code quality. Compensation from the other contributions should be sufficient to cover your efforts on this front.|

[Back to Contents](#contents)

# **How you could Automate your Work**  
- Create a tool that automatically scans the codebase and reduces the steps of code. 
- Create a tool that automatically scans the task descriptions and maps them to descriptions of other tasks. 

[Back to Contents](#contents)
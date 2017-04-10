The CollaboRate process is better than others because it exploits the principle that 'many hands make light work'. The crowd themselves break down the project work, such that you can use the most number of crowd members.  

However, a project governing body made up of one or more SPOCs ((Single Point of Contact)s) solves the resulting issue 'too many cooks spoil the broth'. 

We minimize the efforts needed from the project governing body. The crowd does the maximum work possible. The governing body does activities that are best done by trusted and knowledgeable single point of contacts. The governing body forms the core part of the organization or 'crowdsourcing vendor'.

Following are the responsibilities of the governing body. As mentioned earlier, each responsibility can be assigned to a different SPOC so that each SPOC does not get over-burdened. Responsibilities that are not usually concentrated in other project management model, are mentioned in **bold**.
- customer interaction
- financial transactions
- legal agreements
- hosts the task tracking system. This can be any conventional issue/bug tracking system. 
- enters the project's top-level requirements into the task tracking system as tasks. Each task must not exceed 2000 words. Initial task breakdown will likely involve:
    - requirement validation.
    - **conversion of tabular information to sentences.**
    - **conversion of images and diagrams to sentences.**
    - **Breaking large text into smaller independent texts. Paste sentences that explain the terms used, before the sentence to make independent.**
 
   Please note the following:
   - Requirements validation is very difficult to crowdsource. At present it is out of the scope of this project. We can automate the remaining activities. The creation of such automation tools is out of the scope of this project.
   - UI and UX design (screen design) can be crowdsourced using crowdsourcing model other than CollaboRate. CollaboRate process is intended to measure effort needed to transform text into pseudocode. It does not yet attempt to measure UI creation. This is more an art than a science.

- **sends and receives emails to and from the crowd members and updates the task tracking system accordingly. This can be automated.**
- keeps the confidential codebase (server maintenance, version control)
- **code integration (translating each line of pseudocode as created by the crowd, and adding it to the codebase)**
- code modularization. Note that: 
  - Though code modularization is a search/AI-type problem, it could lend itself to automation. 
  - Codebase should be modularized at the earliest opportunity to prevent unnecessary cost to customer. Project should be sized on number of micro-tasks needed for best modularized code.
- **reuse of pre-existing software libraries (the SPOC(s) should know the software library well. We do not depend on the crowd to learn pre-existing software libraries or further to make effective use of them.)**
- runs the regression test automation suite
- manual acceptance testing
- decides whether the bug is in the regression suite suite or in the software being developed, and files bugs accordingly
- **Task assignments keeping in mind the confidentiality of the code-base.** The Collaborate Intellectual Property Protection security model is based on spreading the the project into tiny pieces assigned to different individuals. So care needs to be taken that people doing multiple tasks on the same project, are assigned tasks that are as unrelated to each other as possible. Note: There is scope to automate task assignments using simple software algorithms and workflows.
- To promote trust in the crowdsourcing vendor, the vendor must share with the crowd members the following:
    - the names and contact details of the crowd members
    - the number of microtasks done by each member 
    - the total number of microtasks in the project 
    
Crowdsourcing vendors will define a mechanism to resolve suspicions raised by crowd members over the number of microtasks done by any particular crowd member. Limited information about the summary of the problem statements broken down by the crowd member suspected of being favored, can be be provided to suspicious crowd member, or an investigating third party in an automated or manual way.  

Below an alternate view of the responsibilities of the Governing Body is presented. It is shown mixed with the crowd responsibilities and also lists some common software development phases and activities.
|df | sdf |
|===|=====|
|asd|sdsa|
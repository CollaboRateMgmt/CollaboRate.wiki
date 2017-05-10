The CollaboRate process is better than others because it exploits the principle that 'many hands make light work'. The crowd themselves break down the project work, such that you can use the most number of crowd members.  

A project governing body made up of one or more SPOCs ((Single Point of Contact)s) solves the issue 'too many cooks spoil the broth' that results with a large number of people working in the same project. 

We minimize the efforts needed from the project governing body. The crowd does the maximum work possible. The governing body does activities that are best done by trusted and knowledgeable single point of contacts. The governing body forms the core part of the organization or 'crowdsourcing vendor'.

Note: In case of any discrepancy in the contents of this page v/s the pages for the various SPOCs, the pages for the SPOCs will probably be more up-to-date.

Following are the responsibilities (areas of specialization) of the governing body. As mentioned earlier, each responsibility can be assigned to a different SPOC, so that each SPOC does not get over-burdened. In case of small or trial projects, one person can take on the responsibility of multiple SPOCs. Responsibilities that are not usually concentrated in other project management models, are mentioned in **bold**.
- Customer interaction
- Financial transactions
- Legal agreements
- Hosts the task tracking system. This can be any conventional issue/bug tracking system. 
- Enters the project's top-level requirements into the task tracking system as tasks. Each task must not exceed 2000 characters. Initial task breakdown will likely involve:
    - Requirement validation.
    - **Conversion of tabular information to sentences.**
    - **Conversion of images and diagrams to sentences.**
    - **Breaking large text into smaller independent texts. Paste sentences that explain the terms used, before the sentence to make independent.**
 
   Please note the following:
   - Requirements validation can be crowdsourced by simply exposing the unvalidated requirements to the crowd. The crowd will come back with questions. The customer may expect or request the crowdsourcing vendor to validate the requirements, as it may be embarrassing to have invalid requirements caught by the crowd. We can automate the remaining activities. The creation of such automation tools is out of the scope of this project.
   - UI and UX design (screen design) can be crowdsourced using crowdsourcing models other than CollaboRate. The CollaboRate process is intended to measure effort needed to transform text into pseudocode. It does not yet attempt to measure UI creation. This is more an art than a science.

- **Sends and receives emails to and from the crowd members and updates the task tracking system accordingly. This can be automated by use of a public website.** Both options (email and website) can be provided, in case the website is blocked for some crowd members due to security policies that may take time to change.
- Keeps the confidential codebase (server maintenance, version control, build automation)
- **Code integration. This involves translating each line of pseudocode created by the crowd, into code and adding it to the codebase. If needed, creating new tasks to be crowdsourced, so that existing functions in the project code or reusable libraries, can be interfaced for reuse.**
- Code modularization. Note that: 
  - Though code modularization is a search/AI-type problem, it could lend itself to automation. 
  - Codebase should be modularized at the earliest opportunity to prevent unnecessary cost to customer. Project should be sized on number of micro-tasks needed for best modularized code.
- **Reuse of pre-existing software libraries. The SPOC(s) should know the software library well. We do not depend on the crowd to learn pre-existing software libraries, or further, to make effective use of them.**
- Validates that the use cases created by the crowd, are necessary and sufficient to validate the root requirement tasks. Investigates any issues found, and files defects against the appropriate tasks of the crowd.
- Runs the regression test automation suite. Investigates whether a bug reported is in the regression test suite. If not, investigates to file defect against the appropriate task of the crowd.
- Manual acceptance testing. This is needed in case there are some bugs in the test automation such that it does not cover all the use cases, or falsely reports that a test case passes.
- **Task assignments, keeping in mind the confidentiality of the code-base.** The CollaboRate Intellectual Property Protection model is based on breaking down the project into tiny pieces. These tiny pieces are then assigned to different individuals. So care needs to be taken that people doing multiple tasks on the same project, are assigned tasks that are as unrelated to each other as possible. Note: There is scope to automate task assignments using simple software algorithms and workflows.
- Royalties on software product sales may be additional income promised to the crowd. In this case, to promote trust in the crowdsourcing vendor, the vendor must share with the crowd members the following:
    - The names and contact details of the other crowd members
    - The number of microtasks done by each member 
    - The total number of microtasks in the project 
    
Crowdsourcing vendors will define a mechanism to resolve suspicions raised by crowd members over the number of microtasks done by any particular crowd member. Limited information about the summary of the problem statements broken down by the crowd member suspected of being favored, can be provided to suspicious crowd member, or an investigating third party in an automated or manual way.  

Below table lists all software development phases and activities, who is responsible for it, and why.

|Activity	|Owner	|Comments|
|---------------|-------|---------------------------------------------------------------|
|Requirements\Gathering into a single document|Requirements SPOC|It is easy for Customer to interact with one person to provide the requirements, rather interact directly with the crowd.|
|Requirements\Conversion of images/diagrams in the document, into text |Requirements SPOC|Need to specify how to measure and quickly validate, before this activity can be crowdsourced under CollaboRate.|
|Requirements\Creating a separate look and feel specification document based on images/diagrams and any relevant text |Requirements SPOC|Look & Feel is more art than engineering. CollaboRate does not yet attempt to crowdsource this.|
|Requirements\Conversion of tables in the document, into text |Requirements SPOC|Can be automated|
|Requirements\Breakdown of pure text requirement document, into descendant requirements that are <= 2000 characters|Requirements SPOC|This activity can be partially automated. Basic text splitting technique is to take (the next) key sentence and precede it with sentences that explain the terms used in the key sentence. In this way, convert the text into paragraphs where each paragraph does not exceed 2000 characters.|
|Requirements\Validation|Requirements SPOC and/or crowd|SPOCs may validate the requirements themselves to avoid the customer from embarrassment, in case the crowd comes across the invalid requirements. Some validation will be done subconsciously by the SPOC, when creating the initial tasks in the task tracking system. Alternately the customer may be fine for requirement validation to be done by the crowd. If after crowdsourcing it is found that some of the root tasks have defects in their description due to invalid requirements, then customer must pay for the extra work done by the crowd to correct the task descriptions.|
|Design\Requirement breakdown into screens (if applicable)|crowd|Crowd members need to only describe screens by name, purpose, input controls and output/read-only fields. However, customers who may want to ensure 'no surprises', may choose to themselves break down requirements into screens and crowdsource the remaining work.|
|Design\Requirement breakdown into simple use cases|crowd|A 'simple use case' is defined as a sequence of function calls (computer activities) that is triggered by a single event such as 'application start', 'button click' etc.|
|Conversion of pseudocode into code|N|Eliminate programming knowledge barrier to crowd participation, also this activity can be automated|
|Design\Review\Breakdown sanity check|Crowd Interaction SPOC|Crowd Interaction SPOC looks at the summaries of the two child tasks, especially when both the child tasks do not request for creation of new functions. This SPOC quickly checks that the task summaries show that the child tasks are different from each other, and are not 'same logic, but operating on different data'.|
|Design\Review\'Simple Use case' review|Requirements SPOC, Customer|The requirements SPOC (and ideally, also the customer) validates that the list of use cases generated by the crowd, are correct and complete. If not, a defect is logged.|
|Coding\Convert 'simple use cases' into pseudocode|crowd|The crowd generates pseudocode in the form of 2-step functions, with guidance from the CollaboRate work breakdown tool.|
|Coding\Third-party library reuse checking|N|Eliminate knowledge barrier to crowd participation, ensure proper and high code reuse by 'library expert' SPOC. We free the crowd from the duplicate effort of having to learn the library. We also free the SPOC from having to perform review and rework for possibly incorrect use of the library by the crowd. This SPOC expects every new task that specifies the creation of a function, and checks whether his/her library satisfies a significant part of this function. If yes, the SPOC reassigns the task to himself. After consulting the Codebase Reuse SPOC, the SPOC may create a new child tasks to calculate global vaariables, that return various values that can be passed as parameters to the reusable function.<br><br>There can be separate SPOCs for various third-party reusable components.|
|Coding\Code reuse checking|N|Not a measurable activity, needs SPOC who is aware of the entire codebase being evolved.|	
|Regression Test Automation - Requirement breakdown and creation of pseudocode|Y|This forms a significant part of the overall project work.|
|Acceptance testing, filing defects and running the regression test suite|N|Not a measurable activity. Running the regression test suite periodically can be automated. Determining whether behavior is as expected or is defective, is entrusted to the SPOC. Crowd members will pass down the defect investigation to the next level in case they do not find anything wrong with the description of their task.<br><br>On correction of a task description, the child tasks need to be corrected. After text correction, the percentage of text changed compared to the overall text of the child tasks is compared. Accordingly a fraction of payment for the incorrect microtask is deducted from the crowd member who created the incorrect microtask. This amount is distributed in equal parts to the crowd members who had to modify their task descriptions.|

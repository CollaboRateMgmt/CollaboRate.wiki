The prerequisite for reading this document is [readme.md](https://github.com/CollaboRateMgmt/CollaboRate/blob/master/README.md).  

The CollaboRate tool's scope is currently limited to the kind of questions needed to break down software development tasks. For the purpose of using the CollaboRate tool for other types of projects, you must consider Software Testing, Maintenance and Customer Support as subsets of software development. You can do this as follows:  

- **Testing**: As already specified, every software development project includes regression test automation. The manual acceptance testing effort that remains, is considered minimal but very important. It will not be crowdsourced.  
 You will execute a testing project as a pure test automation development project. In a reversal of roles, the test automation code will test itself against the code to be tested.

- **Maintenance**: bug fixing and enhancements to existing code are ‘reverse engineering’.  

   Open source projects are reverse-engineered more easily, because there are no security concerns related to their source code.   

   In future there may be projects developed using CollaboRate, that now need to be maintained. In this case we can still securely crowdsource the maintenance work. The root problem statement and its child tasks can be recursively analyzed by the crowd in order to determine where the bug lies, or where the enhancement needs to be plugged in.  

The rest of this process specification will focus on the process of maintaining (reverse engineering) code that was not developed using CollaboRate. In this case:
  - The function at which the analysis starts is provided by the SPOC. The SPOC finds the event handler function associated with the bug or enhancement.
  - You need to be a crowd member who understands the programming language.
  - If necessary, you are willing to learn some of the functions of the reusable libraries used in the code.
  - Instead of writing pseudocode (as done in software development tasks), you mostly analyze code. 
  - You mostly provide descriptions of existing functions, rather than for new functions. These descriptions are used to add documentation to the code. The descriptions improve the speed at which anyone can understand any line of code. 
  - To understand/confirm what a function currently does (it may have outdated documentation), you need to understand/confirm all the lines of code in the function. If a line of code of a function is not clear, then: 
    - Create a child task to reverse-engineer this line of code. 
    - Create another child task to reverse-engineer the remaining lines of the code in the function. You may also need to subsequently update the function, in case it has more than 2 steps of code. See next point for more information.
  - If the function that is being reverse-engineered contains more than 2 steps of code, then you must break down the code in the function into 2 overall steps. A step of code is not the same thing as a line of code. Refer the kind of 2-step functions created by the CollaboRate tool to understand the difference.
  - In the case of bug fixing, for a 2-step function, you comment on whether the function looks buggy or incomplete as per its name/code. If it seems buggy, provide the fix.
  - In the case of enhancements, for 2-step functions, you introduce new function calls where necessary, and describe the shifted old code and new code in the new function call.  
  - In case there are no significant issues with the existing documentation or logic for a 2-steps-of-code function, then in the child task, document that which of its lines needs more analysis. Refer to the CollaboRate tool for the kind of pseudocode it generates. 
  - The '2 steps of code' rule implies that functions must be made parameter-less. An exception is the case of a call to a builtin function, or in case of a call to a function from a reusable library. 
  - The '2 steps of code' rule implies that nesting is allowed only to one level. We allow calls to parameter-less function to be arguments to a builtin function call.
- **Customer Support**: This activity is to break down customer requirements into simple use cases. Customer Support projects can follow the same requirement breakdown process used in software development. The simple use cases can be compared by the SPOC, to existing simple use cases that cover the functionality of the product to support. The delta between the simple use cases if any, can provide inputs to the development team to add new features to the product.
Note: a 'simple use case' is (one of) the functions that is invoked by an event handling function for an event such as 'Button Click', 'Application Start' etc.
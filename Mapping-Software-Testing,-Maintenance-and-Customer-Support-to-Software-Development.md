Prerequisite for reading this document is to read the entire file [readme.md](https://github.com/sohrabsaran/CollaboRate/blob/master/README.md).  

The CollaboRate tool is currently designed to guide people to do software development. For the purpose of using the CollaboRate tool, you must consider software testing, maintenance and customer support are as subsets of software development as follows:  
- Testing: Every software development project must have a parallel regression test automation development project. The basic manual acceptance testing will not be crowdsourced.
- Maintenance: bug fixing and enhancements in existing code are considered as ‘reverse engineering’. You analyze rather than write code. The exception to this is if the function contains more than 2 steps (function calls). That is, the body of the function is too complex as compared to something that the CollaboRate tool would generate, then the code in the function is broken up into sub-functions.
Assuming that the function is not too complex, then in the case of bug fixing, you also comment on whether the function looks buggy or incomplete as per its name/code.  In the case of enhancements, you introduce new function calls where necessary, or comment on which child function should be enhanced.
Note: A 'simple use case' is one that:
  - Begins with an event (can be user-generated e.g. user clicks on a button, or system-generated e.g. on application start)
  - Is applicable for a particular condition of the application (screen values, memory values, database values etc.)
  - If the condition is true, calls a particular function.
- Customer Support:it is breaking down customer requirements to simple use cases. Can follow the same requirement breakdown process used in software development. The simple use cases can be compared by the SPOC to existing simple use cases that cover the functionality of the product to support. The delta between the simple use cases if any, can provide inputs to the development team to add new features to the product.

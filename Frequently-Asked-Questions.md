Q:  Isn't this process exactly the same as UML, with the only difference being that we use text notations instead of picture notations?
A: In CollaboRate, there are 2 major differences from UML’s goals and usage. Firstly, UML is rarely used to go down to the last line of code. For example, sequence diagrams are not usually drawn that cover every line of code. Secondly UML helps people to ‘visualize things’. In the CollaboRate model everything is English text because it is difficult to do work breakdown of a picture. In an environment where we place great importance on accuracy of the English text, even sharing optional diagrams for the root problem statements (tasks) that we crowdsource, is not recommended.

Q: There will be this person who claims to have written one genius line of code that is better than all the other crowd members... how is he or she going to accept that his/her contribution is worth what we say it is?
A: None of the crowd members write code. They only break down tasks into 2 parts. The mental effort for the task breakdown is very similar. We measure only the number of task breakdowns done by each crowd member.

It is the software library reuse SPOC who being experienced and knowledgeable, has to keep the code as small as possible, and write magic one lines by reusing open source libraries etc.

Q: How will people use this tool for both open source and closed source projects at the same time?
A: That depends on the goals of people. Based on what they are trying to achieve, they will decide whether the software that they want to develop using CollaboRate should be open-source or closed-source. The CollaboRate process is slightly simpler for open source projects, otherwise it remains the same.

Q: Here we are measuring pseudocode. How may this contribution be properly measured?
A: The number of work breakdowns are counted (measured), not pseudocode. At lower level tasks that are classified as ‘logic tasks’, these tasks are mostly to create functions. We break down the functions into  2 parts. These 2 parts are joined using pseudocode. Again for logic tasks we don’t count the pseudocode, we only measure or count the fact that the function was broken (into 1 or 2 parts). Please refer the CollaboRate work breakdown guiding tool (wizard) for a better understanding.

Q: The crowd members submit pseudocode. Who will generate the executable?
The programming language SPOC converts pseudocode into code and builds binary executables.

Q: How can we test pseudocode submitted by the crowd?
A: The pseudocode is indirectly tested as follows: The programming language SPOC turns the pseudocode into actual code. The code is then tested via the regression test automation suite developed by the crowd.

Q: How does this take into consideration the tools, technologies and patterns available to a specific technology?
A: In this process, every child task created by the crowd members get scrutinized by the library/framework reuse SPOCs. They are free to themselves split a task into a call to a reusable function, and create a new task to (say) calculate the value of a parameter that will be passed to the function. 

Q: How does this process take care of non-functional requirements?
A: Here I will focus on performance requirements, we can discuss separately on other types of NFRs. Generally the performance requirement is that code should be as optimized as possible, for speed. Optimization mainly depends on compiler used, and caching of already-calculated results. SPOC can choose to cache any function. We can have a separate discussion on function call caching optimization techniques and on compiler optimization. For now you can assume that when we generate the code from the pseudo-code, it will be a bit slower due to nested function calls, but I do not expect much impact even in production.

Q: Won't the excessive use of English language create a lot of misunderstandings and errors in delivery?
A: Note that crowd members do not need to type the child tasks from scratch. They can make a copu of the parent task and then edit it. Penalty system has been devised for errors caused by the crowd members. Errors are more likely to be severe in code (especially undocumented code) than in simple English.
 
Q: Training on this model could be steep, as the users will have to follow key words to maintain a certain convention?
A: There are no key words or conventions. There are just simple processes that involve email communication and simple tool usage. Crowd needs to answer the questions asked by the tool. We can work on improving the text of the tool.
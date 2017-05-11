This page is a brief essay on Estimates in Software Development Projects - how they are currently used, and why. Finally we recommend how they should be used instead. This final recommended use of estimates, forms part of the specifications of the CollaboRate process.

# How are Estimates Currently Used, and Why?

Estimates are usually done at the start of the project and usually form the basis of the project pricing and deadlines. This is true even in Time and Material projects. 

Many Time and Material projects are usually such in name only. Conflicting clauses and/or customer expectations at various levels, will say that the project's estimated work and deadlines must determine the actual project price. The actual work that went into the project is frequently ignored in pricing agreements. One of the main reasons for this, is that everyone knows that 'Time Taken' is not a good equivalent measurement of 'work done' on the project. It does not make sense that on the face of it, the IT Services Company should be rewarded for taking more time on a project.

The Fixed Price Project model is attractive for customers, because the risk of incorrect estimates are borne completely by the IT Services company. For this reason, fixed price projects are advertised by the Sales Force of IT Services companies. However when such projects are executed, in case of underestimation, it leads to customer dis-satisfaction. At the same time, it leads to overwork of the employees of the IT Services company, and frequently, attrition. 

Estimation of project cost and deadline is essential for the customer to determine whether the project meets business goals, in terms of being within budget and within time-to-market. The usual practice that prevails, is for the IT Services Company to provide an estimate. Depending on the customer's budget and time-to-market, the estimate may be slashed by the customer. The IT Services company frequently agrees to the slashed estimate, as they may need to worry about immediate income. Reputation may seem a secondary consideration as compared to profit and indeed, survival.

Customer may claim inability to do the estimation themselves, since they are not as knowledgeable about software development as is the IT Services Company, however this may not always be true. Several IT Services Companies may compete for the same project. The project will frequently get awarded to the lowest bidder - i.e. the company that gave the lowest estimate in terms of cost and time.

Estimates need to be done anyway. Customers and perhaps even the IT Services companies, may like to go with estimates for pricing rather than with actuals. After the project is over, it will be an additional task to count the lines of code, even though LOC tools have become better and more easily available nowadays. Lines of code may be counted differently by different people, mistakes could be made while counting the code or using the LOC tool, and there is no guarantee that how long or complex or even unnecessary, a particular line of code could be. Same issue is true for lines of design documentation, diagrams etc.

Finally, IT Services companies (or rather, the technical workers and architects) may provide 'value additions' and increase the scope of the project. Or they may use some unnecessarily fancy and complex architecture or technology for the project, without being fully up to speed on the architecture/technology. Due to these 'labors of love', people may work extra on the project and still deliver as per the deadline. The IT Services company will now want to charge the customer as per the estimate rather than per actuals, because now the calculations to find the 'agreed-on actuals' and the justification for why the lines of code for the actuals is so high, have both become too complex! 

# Recommended Use of Estimates

We recommend the following outlook on Estimates to both the Customer as well to the the IT Services Company. This is necessarily in the context of using the CollaboRate process for project execution:   

- IT Services companies should compete on the basis of superior code quality, and faster time to completion. Cost should be something that is fair to both the customer and the workers. Any cost advantages per work breakdown if offered, should be due to advantages such as process automation.

- Estimation of project cost and deadline is essential for the customer to determine whether the project meets business goals, in terms of being within budget and within time-to-market. However they should remain as just that. The onus of underestimation needs to be borne by the customer. The IT Services company should be compensated as per the work done. If the budget or timeline is exceeded, the IT Services company should still be paid for the [actual work done (number of binary work breakdowns)](Sizing-a-Project-via-Binary-Work-Breakdown). But the IT Services company should be penalized if the average rate of work was less than a particular minimum agreed rate of work. The IT Services company may further be bound to complete the project within a longer period of some X months, but now without using the 'experimental' CollaboRate model. 

- Estimates of project cost are currently based on concepts such as:
  - gut-feel estimated lines of code for a particular feature
  - number of screens in the application
  - number of fields per screen
  - Simple-Medium-Complex classification of fields etc.   

   Ultimately all these factors are converted to time, based on some average or model productivity of developers. Then time is converted into money. 

   Instead, imagine the use of binary work breakdown, to perform estimation of the same project scope. You will realize that previous methods of estimates are highly inaccurate compared to this method! Moreover, no one will be able to calculate accurately in advance, the number of binary work breakdowns needed to cover the given project scope. What needs to be investigated or at least, estimated is: 
  - How much time does it take a person on average to perform binary work breakdown.
  - What is the size of the team available, that will perform the work breakdown.
  - What should be the cost of a binary work breakdown.
  - How many lines of code would be there in the completed project, with all the code generated by the CollaboRate process (code having no nested function calls, and parameter-less functions). This needs to be agreed to be a guess between both the Customer and the IT Services Company (Crowdsourcing Vendor). An imagination of the maximum lines of code that various screens, algorithms or technology integrations would take, can be listed. This can be done with proper guidance from the Crowdsourcing Vendor, who would have done some trials in this area. Let us keep these lines of code truly at a maximum possible.
  - Based on the above-mentioned estimate, it is possible that the customer's budget may be exceeded, especially if the project is a large one. In that case, the customer is aware that the estimates are all on the high side and it is not possible to imagine the minimum lines of code. The customer should start the development of the highest-priority module, and then see what budget is left after it is built.

- The more time that is spent in refining the estimate, the more accurate will be the estimate. However the estimator will then find himself/herself doing a high-level-design, technology POC, and various other things, in order to arrive at an accurate estimate. One way of handling this is to charge for work breakdown done during estimations. However it is recommended to reduce the scope of the overall project into several prioritized iterations or milestones. The IT service company should directly suggest a small and immediate scope to the customer. Go with bottom up development. Add the non-essential and/or complex features later on to the project scope. For each iteration or milestone, the customer and the IT Services company should agree on an estimation (gut-feel-based) of maximum lines of code that CollaboRate would generate for the milestone.  

   In Agile, we have sprints, fixed time for the sprint and backlogs. In CollaboRate, we have a feature, maximum budget for the feature, and leftover budget. Timelines in CollaboRate are not expected to be an issue, if a large crowd is effectively utilized. 

- It is frequently seen that the IT Services Company or the Customer will want to use a recent technology. Technical unknowns are the destroyers of all estimations! If you or the customer recommend the use of a particular library, ensure that you have an expert in that library, as one of the 'third-party library reuse SPOCs'. Since the CollaboRate process specifies that the responsibility for library or framework reuse does not rest with the crowd, ensure that the SPOC for the library really knows it well.

- IT Service providers must not provide any value-ads that the customer has not requested for. It is not fair to you, and makes it difficult to base the project cost on actual work done rather than on estimated work. In the CollaboRate process, it is very difficult if not impossible, to stray from the original requirements provided by the customer.

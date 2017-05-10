By 'debugfunding' we mean "funding the debugging of bugs, by various rounds of [crowdfunding](https://en.wikipedia.org/wiki/Crowdfunding)". As per the conservative preference of the CollaboRate process, bugs that need troubleshooting, are investigated by the Troubleshooting SPOC. However it is possible that Debugging activities may form a major chunk of the effort needed by the Project Governing Body. So we try to crowdsource the troubleshooting process, and crowdfund its financial incentives, as follows:

1. Every bug that needs to be debugged, has a bug description that describes the actual and expected behavior. It should also tell us the ID of the task (either an initial task, or a 'simple use case' task) from where to start the investigation.

2. In case of a high-level defect (issue whose investigation starts from an initial task), the bug could be in any of the following:
- the bug itself
- any of the tasks ranging from the initial task, to:
  - in case of a missing 'simple use case', the tasks above all the 'simple use cases' that are descendants of this initial task
  - in case of an unwanted 'simple use case', the task above the unwanted 'simple use case'
  - in case of incorrect 'simple use case', the incorrect 'simple use case'

3. In case of a low-level defect (issue whose investigation starts from a 'simple use case' task), the bug could be in any of the following:
- the bug itself
- any of the tasks ranging from the 'simple use case' task 
- actual lines of code in the codebase, that are run during execution of the 'simple use case'

4. Accordingly the crowd interaction SPOC sends a mail to each of the concerned people, with a deadline to check their tasks for any bug that might be partly or fully causing the bug reported.

5. IF a crowd member does not respond in time, then the security deposit for the entire task is deducted, and another crowd member will be given the task to review. For closed-source software, note that doing this is a slight security risk.

6. If a crowd member/technical SPOC responds within the deadline, saying that he or she could not find any bug so far in their tasks/work, then they do not pay any penalty. A new crowd member/SPOC is assigned to re-inspect the task.

7. The above process continues until someone says that they have found a bug in a particular task, that partly or fully causes the original bug reported. The troubleshooting SPOC validates this claim. If invalid, the usual one-microtask penalty applies for reporting invalid bugs. If valid, the previous crowd members who claimed that there was no bug in that particular task, have to now pay a 1 microtask penalty. 80% of this penalty gets distributed among the other crowd members, to compensate them for the needless investigation that they had to do. Unfortunately the compensation received per crowd member decreases, if the number of places where the defect could have been, is more. The liability of the crowd members for failing to find bugs in their tasks, has to be limited to 1 microtask. Finally 20% of the penalty is high enough to provide a reward for the crowd member who found the bug. The more rounds of debugfunding that were needed to find the bug, the more the reward for the crowd member who found the bug.

8. If the bug was found during the first round of crowdfunding itself, there are 0 previous members who claimed that there was no bug in that particular task. In this case, the erring member pays a penalty that is the security deposit for the microtask multiplied by the ratio of the text changed to fix the bug, to the size of the original text. This penalty is distributed equally amongst the other crowd members asked to look into their tasks, as well as the crowd members who need to change the descendant tasks as a result of this fix.

It is seen that the above-mentioned process provides incentives to people to inspect tasks for bugs. The incentive increases with every round of debugfunding. A limiting factor to the debugfunding, may be the the SPOCs have caused a bug, but there are not enough SPOCs available to have further rounds of debugfunding.
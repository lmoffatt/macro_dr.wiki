## What constitutes an Issue?
An issue is anything (an idea, a problem, an observation, a bug, etc..) that drives macro_dr development. So anything that should be taken into account for macro_dr should be an issue.



## When to open a new issue?
we issue an issue when the following:
1) We find a bug or we plan some steps.
2) If an idea of an issue comes to mind in a way that is simple to formulate, we immediately write it down.
3) We have less than 25 open issues, we are bored and some long standing non formulated issue comes to mind.



## Responses to an issue and when to close it?
An issue should drive a response.
The response could be closed in the same issue or it might delegate the solution of the underlying problem by the creation of one or more issues.

Issues that do not delegate are labeled _**final**_.

non-final issues should be closed once we formulate the issues delegated to solve it.

If we later find out that the delegated issues failed to solve the original issue, a new issue is created that reference the closed parent original issue that failed to be solved.


final issues are closed once the problem they refer to is apparently solved.
If later we found that this is not the case, we open a new issue an refer to the closed final issue that was not solved.


We use the Issues facility to guide software development cycle of new functionalities. 
Each stage will be indicated by a **_label_**. There are specific conditions that should be met to close each labelled issue.

## Labels that indicate urgency (or lack of)
### bug
something that makes the program to produce erroneous results. Bug might or not be important, urgent or critical. 

### critical
it should be solved immediately for the program to produce usable results.

### urgent
it has to be solved for the program to provide complete results. 

### important
it has to be solved for the program to provide comfortable results. 

### unimportant
it has to be solved for aesthetically/style reasons. 

### on-ice
for future development

### new functionality
it brings functionalities not possible before





## Which labels indicate stages of software development?

### Problem definition
1) we have to clearly define one or more ways to define the problem that the new functionality solves. 
2) We decide which ones to formulate
3) We should open separate issues for each problem formulation. 

### formulation
1) we should formulate the problem in clear terms, possibly in mathematical terms (in which case the equation label is also indicated), maybe in more that one way.
2) we decided which formulations should be designed. Designs might be mathematical (equation) or not.  
3) we open an issue for each design. 

###  design
1) we design one or more solutions, either computational (classes and functions involved) or mathematical (equations derivations, final formulae). 
2) we decide which solutions to implement
3) we open an issue for each implementation. 

### implementation
1) we code the implementation of a design. 
2) the implementation should compile (label) and run (label). 
3) we open an issue with the verification of the implementation

### verification
1) if the verification is straightforward (label), we use a single issue to define, formulate , design and implement it. If it is complex, we just define the verification. 
2) For straightforward verification we should have implemented the verification and found a response.  
For complex verifications we label this verification as definition an follow the rules for problem definitions. 

### verification analysis
1) We analyze the result of the verification.  Either passed the verification or failed. If passed the issue is closed and no other issue is opened. If failed we discuss further steps in terms of the appropiate level, it might fail at the implementation level in which case we open an implementation issue or it might be the case that we detect an error at a deeper level, might be the design was wrong or we formulated the wrong problem. It might be the case that alternative options being implemented or designed solve the underlying problem and the issue might be closed too. 

 


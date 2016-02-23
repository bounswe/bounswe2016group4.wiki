## What are the symptoms of software development problems?
![](https://i.imgsafe.org/75199ed.jpg).
* Poor software quality
* Unacceptable software performance
* Software that is hard to maintain or extend
* Inaccurate understanding of end user needs
* Inability to deal with changing requirements
* Late discovery of serious project defect

## What has been the traditional approach to software development?

* The traditional approach is sometimes called the ["waterfall development"] (https://github.com/bounswe/bounswe2016group4/wiki/Life-Cycles#what-are-the-models-).    
* Requirements Analysis
* Design
* Code
* Subsystem Testing
* System Testing

First **all the requirements are defined**, then **the design is completed**, and finally **the code is written and tested.**

## What are the root causes of poor software development?

* Ambiguous communication (to see more about the importance of communication visit [Communication](https://github.com/bounswe/bounswe2016group4/wiki/Communication) page)    
* Overwhelming complexity
* Insufficient testing
* Insufficient requirements management
* Undetected inconsistencies among requirements, designs and implementations
* Brittle architecture

##What are the best practices in software engineering?

* Develop iteratively
* Manage requirements
* Use component architecture
* Model software visually
* Verify quality
* Control change

Best practices are a set of empirically proven approaches to software development.They are called "best practices" not because we can precisely quantify their value but rather they are observed to be commonly used in industry by successful organizations.


## Best Practices address the root causes of poor software development

**1.Develop Iteratively**

* Critical risks are resolved before making large investments
* Initial iterations enable early user feedback
* Testing and integration are continuous
* Objective milestones provide short term focus

**2.Manage Requirements**  
![](https://i.imgsafe.org/05c2a16.png).  
* Requirements are dynamic - expect them to change during software development
* User's own understanding of the requirements evolves over time
* Gain agreement with user on what the system should do and not how
* Maintain forward and backward traceability of requirements

**3.Use Component Based Architecture**

* Using components permits reuse
* Choice of thousands of commercially available components
* Improved maintainability and extensibility
* Promotes clean division of work among teams of developers

**4.Visually Model Software**

* Visual modeling improves our ability to manage software complexity
* Capture the structure and behavior of components
* Hide or expose details as appropriate for the task
* Promote unambiguous communication

**5.Verify Software Quality**

* What is quality?  
- The characteristic of producing a product which meets or exceeds agreed upon requirements by some agreed upon objective measures.
* Software problems are 100 to 1000 times more costly to find and repair after deployment
* Develop test suites for each iteration and test for         
        ** Functionality          
        ** Reliability          
        ** Performance         

**6.Control Changes to Software**

* Without explicit control parallel development degrades to chaos
* Decompose the architecture into subsystems and assign responsibility of each subsystem to a team. Establish secure workspaces for each team i.e. each team is isolated from changes made in other workspaces.
* Establish an enforceable change control mechanism where
* Change requests are prioritized
* Impact of the change request is assessed
* Plan put in place to introduce change in a particular iteration

## References
https://www.cs.utexas.edu/~mitra/csSummer2014/cs312/lectures/bestPractices.html
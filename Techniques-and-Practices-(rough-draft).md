Some tips and techniques that can help make programming into something more fun, sustainable, and inspiring for other areas of life...

### Branch by Abstraction

This is a technique to make large-scale change without disrupting the operation. 

A layer of abstraction is created between the part of the software that will not be changed (e.g. the interface) and the part that is to be changed (e.g. moving to a new database). We then start to gradually implement the changes, swapping over the functionality from the old part to the new part via the abstraction layer, so operations are not disrupted. More on [branch by abstraction](http://polysingularity.com/branch-by-abstraction/).


### Test by Abstraction

A new feature is to be implemented into the software. We first create a mock-up that does not affect the essential functioning of the program and test its functionality. Once we know it works, we make a switch between the vital part and the new part, without disrupting the operations.


### Less Code, More Modules

A good commit is when the code is removed. It makes sense to separate operations into separate modules, which then are connected together according to the specific purposes. Repeating chunks of code should be avoided.


### MVC

Model-View-Controller


### Abstract Replacemenet

Sometimes a complex task, in order to be resolved, has to be coarse-grained (i.e. simplified into bigger, easier to operate blocks). Once it is resolved on that macro level, we can zoom back in and work on the smaller scale again (e.g. using sin and cos functions in math to resolve complex equations as the sin/cos allow different kind of operations and relationships).


### Contextual Shifting

When encountering unresolvable problem, trying to look at it from a different perspective. Is that functionality really needed? Can it be resolved in a different way? How could the same purpose be served in a different way?


### Persistence vs Asking Questions

When trying something that doesn't work for more than 20 minutes, formalize the problem into a question, post it on StackOverflow (or ask colleagues), and work on something else until the answer arrives. If no answer arrives, try contextual shifting above.


### Branching

What we can learn from Git is that it makes sense to create branches that relate to certain milestones, so there's always a way to trace back genesis of a program. Also, there is a possibility to work on several features in parallel and to come back to one branch in order to be informed about the other. 


### Winnerless Competition

Nonequilibrium stability and sensitivity to external environment is best maintained when there are several forces at play. So it makes sense to focus on several (2-3) different aspects of the software at once, so that one does not get stuck into some kind of tunnel vision.  


### Refactoring

Always come back to the code and ask how it could be more elegant and efficient.


### User Proposition Hypothesis

The product should always serve a certain purpose that's clearly identifiable.


### Gradual Implementation

It makes sense to implement the features gradually, so that users can learn them easier. Plus they may then also influence which features appear at what time.


### Think API

Interfaces allow many possibilities, but with an API always in mind we can build more robust, easy-to-use, clear software. Every new feature should be implemented in API as well before it's finalized, to make sure it's not just some momentous gratuitous fruit of imagination, but a practically feasible feature that adds value also for interoperability. 


### Deadlines and Rhythms

Relate processes back to the human timescale.


### Asynchronicity

When everything happens at the same time, we are forced to think of processes as co-isolated multiplicities that interact on the global level and yet retain their essence. It then becomes less about the narrative and more about the relations of one functionality towards the other. There is no more chronology of events, rather, there are happenings that consist of temporary synchronizations across various modules to fulfil a specific task (usually triggered by users). The narrative then has multiple possible flows, which may freely relate to one another depending on the context, intention and circumstances. 
TODO: Think of a network structure that could be implemented to deal with something like that.

### One Step at a Time

Changing everything at the same time creates more possibilities for unexpected interactions. In the best traditions of scientific experiments, change one parameter, test, see how it affects the rest, move on, change the next one, etc.


### Next Step

Before making a break it's always good to know what should be done next (can also be that the next job is to find out what is to be done next:)


### Along the Flows

When there is a task to be done, identify it as a flow. See what other flows it may help flow, so that the cumulative flow is beneficial for the whole project. If the task is against the flow then it should reconsidered using a different perspective.


### Unresolved Issues

Sometimes there are unresolved issues. One way of dealing with them is to pretend like it's resolved and imagine what needs to be done after that, create it, and then come back to the issue. It's important to understand also that the resolution that is about to come will be congruent with the next step that is already made, so what was created based on what has not been resolved does not have to be rewritten too much.


### Checking Assumptions

Often there is an assumption about how something works. However, checking the internal processes (or a library) might reveal a different logic at work that assumed before and lead to a different solution.


### Persistence

Should be directed towards the flow, not towards the wall or a solution that is stuck.


### Crutches

Sometimes crutches might be used to hold the code together. However, at a certain degree of complexity they won't work anymore. Which means that one either has to stop implementing new features or do a rewrite of the function that crutches were achieving, in order to reduce the complexity and make evolution possible.


### Dependencies

Some applications depend on other applications to work and even though it might be not so obvious at first, updating those dependencies may also positively affect the process and resolve some issues.

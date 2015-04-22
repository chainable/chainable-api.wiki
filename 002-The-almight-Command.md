![Command](http://i.imgur.com/jfB7SGZ.png) 

The Command is the main actor at the stage. It represents a unit of work. A Command has only one method: ```execute(ExecutionContext ctx)```. The command should retain no state, and act only upon the Execution Context that it receives as an argument. Commands together forms a Chain, so that a complex transaction can be created from logical executions of Commands. 

The possible returns of a Command are: 
* **CONTINUE:** the execution of the Chain will continue until it's finished. 
* **FINISHED:** ends the execution of the Current Chain (yes, they can be nested as we will see it in a moment). Once a Chain is finished, all the ```filter.postHandle(ExecutionContext ctx)``` are executed in the reversed order in which they are registered.
* A third scenario is when an **ERROR** occurs, the default behavior is to stop the chains and execute the Filters (again, in the reversed order in which they are registered), but you can choose to override or provide a custom ```SkipPolicy(Exception exceptions...)``` to continue the execution of the other commands/chains.

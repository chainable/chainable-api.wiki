![Command](http://i.imgur.com/jfB7SGZ.png) 

The Command is the main actor at the stage. It represents a unit of work. A Command has only one method: ```execute(ExecutionContext ctx)```. The command should retain no state, an act only upon the Execution Context that it receives as an argument A Command acts upon the state passed to it through a context object, but retains no state of its own. Commands together forms a Chain, so that a complex transaction can be created from logical executions of Commands. 

The possible returns of a Command are: 
* **CONTINUE:** the execution of the Chain will continue until it's finished. 
* **FINISHED:** ends the execution of the Current Chain (yes, they can be nested as we will see in a moment). Once a Chain if finished all the ```filter.postHandle(ExecutionContext ctx)``` are executed in the reversed order in which they are registered.
* A third scenario is when a **ERRORs** occur, the default behavior is to stop the chains and execute the Filters (again, in the reversed order in which they are registered), but you can choose to override or provide a custom ```SkipPolicy(Exception exceptions...)``` to continue the execution of the other commands/chains.

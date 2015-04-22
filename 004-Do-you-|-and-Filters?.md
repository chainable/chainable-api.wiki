![Filters](http://i.imgur.com/2Otvfng.png)

As [Wikipedia Filter article](http://en.wikipedia.org/wiki/Filter_%28software%29) states: 
>A filter is a computer program or subroutine to process a stream, producing another stream. While a single filter can be used individually, they are frequently strung together to form a pipeline.
Some operating systems such as Unix are rich with filter programs. Windows 7 and later are also rich with filters, as they include Windows PowerShell. In comparison, however, few filters are built into cmd.exe (the original command-line interface of Windows), most of which have significant enhancements relative to the similar filter commands that were available in MS-DOS. OS X includes filters from its underlying Unix base but also has Automator, which allows filters (known as "Actions") to be strung together to form a pipeline.

Just like commands, filters should not retain state and just operate and transform the ```ExecutionContext```, in fact, the ```Filter``` is indeed a specialization of a ```Command```. It's ```Filter.execute(ExecutionContext ctx)``` will always return a ```ExecutionState.CONTINUE``` and the real magic are the new methods included in this Interface.

There are two methods aside from the execute borrowed from the Command:

* The ```Filter.preHandle``` is invoked at the start before a ```Chain``` is executed.
* The ```Filter.postHandle``` is invoked at the end of the execution of a ```Chain``` 

Here is a diagram of the filters added to a example chain
![Chain](http://i.imgur.com/M96Dq9M.png)

The Filters are executed in order in the beginning of a chain execution and in a reversal order on the way out, just like the [Pipes and Filters patterns](https://msdn.microsoft.com/en-us/library/dn568100.aspx) dictates to.


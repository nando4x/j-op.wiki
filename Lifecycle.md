A Jop application lifecycle can be explain with this diagram:

![Image of lifecycle](images/AppPhases.png)

##Handle Request phases
in this phase when some page request arrive it's processed by dispatcher

##Page searching phases
when dispatcher process request at first search the requested page to check if already parsed and compiled  

##Page parsing phases
if the page is not yet parsed the framework read the page file and parse it from top to bottom searching the blocks, for every block execute this sequential steps:

	* read DOM element attributes of the block and compile the expressions if present
	* read all DOM child element and if is jexp compile the expression, otherwise if a nested block start this steps for it
	* read all attributes of child element that is not block and compile the expressions if present   

When parsing and compiling finished the page, all block, attributes and other data structures are tagged as parsed and cached on runtime memory.

##Page action phases
      
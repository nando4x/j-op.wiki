A Jop application lifecycle can be explain with this diagram:

<p align="center">
  <img src="images/AppPhases.png">
</p>

## Handle Request phase
In this phase when some page request arrive it's processed by dispatcher

## Page searching phase
The dispatcher process request at first search the requested page to check if already parsed and compiled, if found it render page otherwise parse and compile it  

## Page parsing phase
If the page is not yet parsed the framework read the page file and parse it from top to bottom searching the blocks, for each block it execute this sequential steps

* it read DOM element attributes of the block and compile the expressions if present
* it read all DOM children element and if are jexp compile the expression, otherwise if is a nested block start this steps for it
* read all attributes of children elements that is not block and it compile the expressions if present    

When parsing and compiling finished, the page, all block, attributes and other data structures are tagged as parsed and cached on runtime memory.

## Page action phase
This is the phase of submission form, when a request corresponds to a form submission request the dispatcher get all form data and execute the expressions attached to every [onAction](jop_onaction-attribute) attribute, then it execute expressions for every form control that correspond to the form data

## Page rendering phase
In this phase get all blocks previously parsed from top to bottom and it execute relative expressions, it render for every DOM element with expression and if a nested block executes this phase for it. Then executes the attribute expressions and render them. Of evety blocks clear the expressions cache before execute them. 
Finally the dispatcher return page rendered

# Block ajax lifecycle
When receives a single block ajax request this is the lifecycle 
 
<p align="center">
  <img src="images/BlockPhases.png">
</p>

## Block ajax request
In this phase when some block request arrive it's processed by dispatcher

## Block action phase
This phase is similar to page's phase but relative only to block and its nested blocks 

## Block rendering phase
This phase is similar to page's phase but relative only to block and its nested blocks.
Finally the dispatcher return block rendered and also render and return every block that reference those bean called in action phase, or some other application phase, that has monitor activated ([Bean monitor](bean-monitor))  
 
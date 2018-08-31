A Jop application lifecycle can be explain with this diagram:

![Image of lifecycle](images/AppPhases.png#center)

img[src*='#center'] { 
    display: block;
    margin: auto;
}

##Handle Request phase
In this phase when some page request arrive it's processed by dispatcher

##Page searching phase
The dispatcher process request at first search the requested page to check if already parsed and compiled, if found it render page otherwise parse and compile it  

##Page parsing phase
If the page is not yet parsed the framework read the page file and parse it from top to bottom searching the blocks, for each block it execute this sequential steps:

	* it read DOM element attributes of the block and compile the expressions if present
	* it read all DOM children element and if are jexp compile the expression, otherwise if is a nested block start this steps for it
	* read all attributes of children elements that is not block and it compile the expressions if present    

When parsing and compiling finished, the page, all block, attributes and other data structures are tagged as parsed and cached on runtime memory.

##Page action phase
This is the phase of submission form, when a request corresponds to a form submission request the dispatcher get all form data and execute the expressions attached to every [onAction](jop-onaction-attribute) attribute, then it execute expression for every form control that correspond to the form data
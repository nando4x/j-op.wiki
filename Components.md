This is a diagram of Jop components

<p align="center">
  <img src="images/Components.png"/>
  <p align="center">components schema</p>
</p>


# Page
The page is a normal html page that contains one or more blocks.

In this pages can be include all native javascript library with:<br>
<br>
`<script jop_head="true"/>`<br>
<br>
when page is rendered will be substitute with all scripts necessary

# Block
The blocks are essential part of an Jop application, basically are html blocks with a specific attributes that start with jop_ prefix ([here complete list of attributes](Attributes)).<br>
<br>
	`<div jop_id>`<br>
	`contents of block`<br>
	`</div>`<br>
Blocks are identified by [jop_id](jop_id-attribute) attribute that can be explicit or implicit if there is another jop attribute

The block can have also nested blocks

The block attributes can contain java expression that follow this syntax:

	java{java code}

where java code can be multiple instructions, every one have to terminate with **;** and the last instruction have to be **return** with a String type. 

After the page is rendered each block can be rendered again by ajax request 
  
# Expression
Inside the block can be the expressions that consist in a particular tag `jexp` with inside java code:

	<jexp>{java code}</jexp>

where java code can be multiple instructions, every one have to terminate with **;** and the last instruction have to be **return** with a String type. Some jop attributes require java expressions that return a specific type (like [jop_rendered](jop_rendered-attribute), [jop_repeater](jop_repeater-attribute))


# Bean
Beans are normal java bean object that can be referenced inside expression and they can be monitored too intercept when are called. 

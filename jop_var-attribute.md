# jop_var

Attribute to define variables for block expressions.

One variable can be defined with name and own full name java class type, this attribute can accept one or more variables separated from character ;.
The variable type must be an Object type and NOT a primitive type (like int, boolean, etc.)
Remember that variables are available only inside the block and not on attributes of the block.    

**example:**<br>
* `<div jop_var="(java.lang.String)var1;(java.lang.Integer)var2"><jexp>{var2="test"; var2=0; return null;}</jexp><jexp>{ return var1 + " - " + var2;}</jexp></div>`<br>the runtime result will be:<br>`<div jop_id="[page name].1">test - 0</div>`<br><br>

The variables can be pass to java expression from a client side by ajax call with the PostBlock method that accept an argument as json data 
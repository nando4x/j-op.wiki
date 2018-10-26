# jop_onaction

Attribute to manage form action: this attribute have to contains a java expression that will be called on action phase performed on form submit.
The action phase execute onaction expression of triggered block and every onaction expression for each its nested blocks after that form tags expressions is executed, both for the current and nested.

**example:**<br>
* `<form jop_onaction="java{$bean.action(); return null;}">`<br>`<div jop_onaction="java{$bean1.action1(); return null;}">...`<br>`</div>`<br>`</form>`<br>when form is submitted call method action of bean object (main triggered block) and method action1 of bean1 object (nested block) 
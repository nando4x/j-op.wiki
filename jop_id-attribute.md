title: Jop ID
# jop_id

Attribute for basic jop block identifier.

It must unique identifier on the page, you can define a value for specific identifier or can omit value to auto
assign an identifier.<br>
At runtime the identifier will be compiled whit a page name prefix inside square parenthesis.

**example:**<br>
* `<div jop_id="myid">...</div>` to assign a specific id, the runtime result will be:<br>`<div jop_id="[page name].myid">...</div>`<br>
* `<div jop_id>...</div>` to auto assign an numeric id, the runtime result will be:<br>`<div jop_id="[page name].1">...</div>`<br> 

This attribute is implicit and so if is omitted but is present another jop attribute, at runtime jop_id will be present with auto assigned value

**example:**<br>
* `<div jop_render="...">...</div>` the runtime result will be:<br>`<div jop_id="[page name].1">...</div>`<br>

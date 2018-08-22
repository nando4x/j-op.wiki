# jop_rendered

Attribute for conditional rendering of block.

This attribute accept only a boolean java expression, if return true the block will be rendered otherwise the block will not be present in runtime page.

**example:**<br>
* `<div jop_rendered="java{return true;}">...</div>` this block will be rendered if condition is true, in this case will be always true
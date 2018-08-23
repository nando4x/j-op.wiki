# jop_include

Attribute to include a page inside block, the page can be only a file on the same context root, not result page from servlet. The page content is rendered and compiled before included inside block. 

The page path is relative to page parent path and if you use absolute path (start with /) will be referenced to context root.

Inside the block it's possible to specify some parameters whit the `param` tag like this:
* `<param name="`_name of parameter_`">`_value of parameter_`</param>`
This parameters can be read in the expression of included page using object `appContext` with method `getParameterAsString`

**example:**<br>
* `<div jop_include="`_page path name_`"><param name="par1">html</param></div>` at runtime inside the block will be placed the content of page:<br>`<div ..."><div>test page with param: html</div></div>`<br> with this page:<br>
 `<div jop_id>test page with param: <jbean>{return appContext.getParameterAsString("par1");}</jbean></div>`


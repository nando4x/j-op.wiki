The widgets are special blocks for graphical purpose that can be placed on html with special tag jwdg, when page is parsed the tag is replaced with html code defined in a template file and then it's parsed and compile as a normal block. It's possible to define jop_attributes for the widget but only those referenced in template file will be compiled, a special attribute type defines which widget use.
  
* Example: `<jwdg type="accordion">...</jwdg>`

The widgets can have the content markers that consist in special tag (start with wdg_) that will be place the passed contents in the position where marker is placed on template file.   

* Example: `<jwdg type="accordion"><wdg_title>my title</wdg_title><wdg_content>Content test</wdg_content></jwdg>`<br>the resulting block will be: `<div ...>`<br>
`<div ...>`<br>
`<div ...>`<br>
`<span class='wdg_arrow'></span><span class='wdg_title'>my title</span>`<br>
`</div>`<br>
`<div ...>Content test</div>`<br>
`</div>`<br>
`</div>`


## Custom widget and templating
To create a custom widget follow this steps:

1. create class source file with the name that you want assign to type 
2. create template file (with extension .tmpl) with the same name class into package templates under package of the class file  
2. setting web.xml parameter jop.customwidget.package with class package

If your widget is implemented only via templating language the class source file can be omitted.

### Template language
The template file is a normal html file and can accept all html, css and javascript language element.
The first block with a jop attribute will become the main parent block.
Every attribute (jop and not) passed to widget will be placed where there is the same attribute tag with $ prefix, example:<br>
* this is the template:<br>
`<div jop_id $jop_rendered>`<br>
&nbsp;&nbsp;&nbsp;`<div $class>widget content</div>`<br>
`<div>`<br><br>
this is widget reference:<br>
`<jwdg type="mywdg" jop_rendered="java{return true;}" class="myclass"></jwdg>`<br><br>
this is the block resulted:<br>
`<div jop_id jop_rendered="java{return true;}">`<br>
&nbsp;&nbsp;&nbsp;`<div class="myclass">widget content</div>`<br>
`<div>`<br>

In the template file can be the content markers (those tag start with wdg_) that mandatorily must have the terminator tag, if you want to put some code before and after the marker place you code inside the marker tags and 
add the marker name with $ prefix exactly where you want to put you content, example:    

* this is the template:<br>
`<div jop_id ..>`<br>
&nbsp;&nbsp;&nbsp;`<wdg_mymarker><b>$wdg_mymarker</b></wdg_mymarker>`<br>
`<div>`<br><br>
this is widget reference:<br>
`<jwdg type="mywdg">`<br>
&nbsp;&nbsp;&nbsp;`<wdg_mymarker>my text</wdg_mymarker>`<br>
`</jwdg>`<br><br>
this is the block resulted:<br>
`<div jop_id ....>`<br>
&nbsp;&nbsp;&nbsp;`<b>my text</b>`<br>
`<div>`<br>


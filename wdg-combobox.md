This widget show a combobox to chose an item of selection list, it's composed to an clickable inout that show a list of item selectable, when chosen an item the valur input is set with the value of list item       

Markers:<br>
Name|Description
----|-----------
wdg_item | html show as accordion title


Atributes:<br>
Name|Description
----|-----------
jop\_converter | see [jop_converter](jop_converter-attribute)
jop\_support\_data | see [jop_converter](jop_converter-attribute)
jop\_repeater | see [jop_repeater](jop_repeater-attribute)
jop\_var | see [jop_var](jop_var-attribute)
jop\_status | see [jop_repeater](jop_repeater-attribute)
value|value attribute for input element of combobox, normally contains the value expression
data-value|data attribute for every list item, if present this will be the chosen value


**example:**<br>
* `<jwdg type="combobox"`<br> 
&nbsp;&nbsp;&nbsp;`jop_repeater='java{return $helloWorld.getList();}'`<br>
&nbsp;&nbsp;&nbsp;`jop_var='(test.testbean$list)var'`<br>
&nbsp;&nbsp;&nbsp;`jop_status="status"`<br>
&nbsp;&nbsp;&nbsp;`jop_converter='test.testbean$Converter' jop_support_data='java{return $helloWorld.getList();}'`<br>
&nbsp;&nbsp;&nbsp;`value='java{return appContext.mngInput($helloWorld,"clist",value);}'>`<br>
&nbsp;&nbsp;&nbsp;`<wdg_item data-value='java{return var.code;}'>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<jbean>{return var.value+"-"+(status.getSize()-status.getIndex());}</jbean>`<br>
&nbsp;&nbsp;&nbsp;`</wdg_item>`<br>
`</jwdg>`
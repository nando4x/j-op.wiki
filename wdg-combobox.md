This widget show a combobox to chose an item of selection list, it's composed to an clickable inout that show a list of item selectable, when chosen an item the value input is set with the value of list item       

Markers:

Name|Description
----|-----------
wdg_item | html show as accordion title


Atributes:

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
&nbsp;&nbsp;&nbsp;`jop_repeater='java{return $bean.getList();}'`<br>
&nbsp;&nbsp;&nbsp;`jop_var='(MyClass$list)var'`<br>
&nbsp;&nbsp;&nbsp;`jop_status="status"`<br>
&nbsp;&nbsp;&nbsp;`jop_converter='MyClass$Converter' jop_support_data='java{return $bean.getList();}'`<br>
&nbsp;&nbsp;&nbsp;`value='java{return appContext.mngInput($bean,"clist",value);}'>`<br>
&nbsp;&nbsp;&nbsp;`<wdg_item data-value='java{return var.code;}'>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<jbean>{return var.value+"-"+(status.getSize()-status.getIndex());}</jbean>`<br>
&nbsp;&nbsp;&nbsp;`</wdg_item>`<br>
`</jwdg>`<br>
>In this example the bean is this the java class<br>
```
public class MyClass {
	private list clist;
   	public void setClist(list lst) {
	   this.clist = lst;
    }
   	public list getClist() {
	   return this.clist;
   	}
	public list[] getList () {
	   list r[] = new list[2];
	   r[0] = new list();
	   r[0].code = "1";
	   r[0].value = "111";
	   r[1] = new list();
	   r[1].code = "2";
	   r[1].value = "222";
	   return r;
   }
   public class list {
	   	public String code;
	   	public String value;
		/* (non-Javadoc)
		 * @see java.lang.Object#toString()
		 */
		@Override
		public String toString() {
			// TODO Auto-generated method stub
			return this.value;
		}
   }
   public static class Converter implements com.nandox.jop.core.Converter {
		@Override
		public Object asObject(WebAppContext Context, Object Data, String Value) {
			list[] arr = (list[])Data;
			for ( int ix=0; arr!=null&&ix<arr.length; ix++ ) {
				if ( arr[ix].code.equals(Value) )
					return arr[ix];
			}
			return null;
		}
		@Override
		public String asString(WebAppContext Context, Object Data, Object Value) {
			if ( Value != null )
				return ((list)Value).value;
			return null;
		}
	}
}
```
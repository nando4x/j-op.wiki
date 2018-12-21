# jop_converter

Attribute for define a converter of an expression, APPLY ONLY ON FORM TAGS OF THE BLOCK. This attribute have to contains the class full name (it accept nested class too) of converter implementation. The converter class have to implement [com.nandox.jop.core.Converter](...) interface with methods asObject (for input conversion) and asString (for output conversion), the input conversion consist in conversion of the value inputed on html element into java object passed on value expression of the same element, the output conversion consist in conversion of object (return from value expression) into string and passed as value attribute of html element.          

This attribute can have [jop_support_data](jop_support_data-nestattribute.md) attribute that contains an expression  that return the data passed as Data argument of method asObject and asString.

**example:**<br>
* `<input jop_converter="mypack.MyClass$Converter" jop_support_data="java{return 100;}" value='java{return appContext.mngInput($mybean,"props",value);}'/>`<br><br>In this example This is the java class<br>
```public class MyClass {
	private int value;
	public int getValue() {
		return this.value;
	}
	public void setValue(int val) {
		this.value = val;
	}
	public static class Converter implements com.nandox.jop.core.Converter {
		@Override
		public Object asObject(WebAppContext Context, Object Data, String Value) {
			return Integer.valueOf(Value) * ((Integer)Data);
		}
		@Override
		public String asString(WebAppContext Context, Object Data, Object Value) {
			if ( Value != null )
				return ""+Value;
			return null;
		}
	}
}
```
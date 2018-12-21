# jop_validator

Attribute for define a validator of an expression, APPLY ONLY ON FORM TAGS OF THE BLOCK. This attribute have to contains the class full name (it accept nested class too) of validator implementation. The validator class have to implement [com.nandox.jop.core.Validator](...) interface with method validate, when this method is call the form tags value is passed (if converter is present will be converted value) and if it is not considered valid rise the ValidationException otherwise return nothing.          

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
			return Integer.valueOf(Value * ((Integer)Data) );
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
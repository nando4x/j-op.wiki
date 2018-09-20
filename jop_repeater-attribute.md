# jop_repeater

Attribute for repeat content of a block.

This attribute accept only a java expression that have to return an array or Collection class, for each element of returned object the block will be repeated.
This attribute can have some nested attribute: jop\_var and jop\_status.
* jop\_var: the first variable of the list have to contain the class full name type and name of object that will contains every single element of repeater. It's possible to omit the full name type if the expression of jop_repeater can return an instanced Collection or Array object with element certain type
* jop\_status: contain the name of instance of class [Repeater.Status](...), this class have index property for `index` of current element and `size` for a total size of array/Collection 

**example:**<br>
* `<div jop_repeater="java{return $bean.getArray();}" jop_var="(java.lang.String)var1" jop_status="status"><div><jexp>{return status.index;}</jexp> - <jexp>{return var1;}</jexp></div></div>` or `<div jop_repeater="java{return $bean.getArray();}" jop_var="var1" jop_status="status"><div><jexp>{return status.index;}</jexp> - <jexp>{return var1;}</jexp></div></div>` the runtime result will be:<br>`<div jop_id="[page name].1#1"><div>0 - first</div><div>1 - second</div></div>`<br><br>In this example the bean is this the java class<br>
```
public class MyClass {
	String data[] = {"first","second"};
	public String[] getArray() {
		return this.data;
	}
}
```
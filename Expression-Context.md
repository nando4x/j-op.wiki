Java expression is code executed inside a standard method `invoke` of a internal class created at runtime that implements `ExpressionExecutor`.

In the expression code is available this objects:

* appContext	that implements [BeanAppContext](...)
* Value			is a generic type object that contains the input value of form control
* NativeValue	is a representation of Value in String type  
* java beans referenceable by the bean name (actually is supported only spring framework) like this: `$beanname`, follow this example:
```
{
	$mybean.method();
	...
	...
}
```
* run time variables referenceable by the name. The run time variables are create by attribute jop\_var (for example see [repeater](jop_repeater-attribute) attribute), follow this example:
`<div jop_repeater='java{return ["string1","string2"];}' jop_var="(java.lang.String)var1"><jexp>{ return var1;}</jexp></div>` 

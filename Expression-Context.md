Java expression is code executed inside a standard method `invoke` of a internal class created at runtime that implements `ExpressionExecutor`.

In the expression code is available this objects:

* appContext	that implements [BeanAppContext](...)
* Value			is a generic type object that contains the input value of form control
* NativeValue	is a representation of Value in String type  
* java beans referenceable by the bean name with $ prefix (actually is supported only spring framework) like this: `$beanname`, follow this example:
```
{
	$mybean.method();
	...
	...
}
```
* run time variables referenceable by the name. The run time variables are create by attribute [jop_var](jop_var-attribute) 

# Caching system
When expression is compiled the code is compared with already compiled expression and if them are equal (the white space is not considered) will share the same compiled class. Every compiled expression has own value cache system where the result value is cached when expression is executed the first time, if expression run again inside the same block the cached value is returnd instead than real to execute the expression code. The block phase render begin will reset all cached values for the expressions associated at this block.
The expressions of the jop attributes will be every reset before execution.         
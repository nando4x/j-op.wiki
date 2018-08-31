Java expression is code executed inside a standard method `invoke` of a internal class created at runtime that implements `ExpressionExecutor`.

In the expression code is available this object:

* appContext	that implements [BeanAppContext](...)
* Value			is a generic type object that contains the input value of form control
* NativeValue	is a representation of Value in String type  
* java beans referenceable with the bean name (actually is supported only spring framework) like this: `$beanname`
Example:
```
{
	$mybean.method();
	...
	...
}
```
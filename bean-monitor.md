A bean monitor consist in the possibility to monitor some methods of an bean object and intercept when they are called.
To activate monitor it'e need use the java annotation @JopMonitor on a method or on class.
When some of this methods is called the blocks that contain the expressions where bean is referenced will be marked to be refresh and will be rendering and returned at the first incoming ajax request. 

Actually the monitor system is implemented by cglib proxy.

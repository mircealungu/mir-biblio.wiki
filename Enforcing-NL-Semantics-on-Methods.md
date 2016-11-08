NL is an opportunity for enforcing the principle of least surprise. 

The compiler should not allow one to write code where the method does
something else than it promises to do. 

E.g. the Thread>>interrupted in java
<https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.html#interrupted()>
which although lets you think that it's only a test, also clears the interrupted bit.

In Polite we would have: 

    Thread#is interupted

could raise a compiler error if the method attempts to modify state. 
After all, a boolean test, should never change the state. 




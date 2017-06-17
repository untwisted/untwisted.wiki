Events can be any kind of python objects but it is interesting to have a reliable scheme 
to define new events. Untwisted implements the get_event function that returns a unique event.

~~~python
>>> from untwisted.event import get_event
>>> 
>>> LOAD = get_event()
>>> 
>>> print LOAD
24
>>> FOUND = get_event()
>>> 
>>> print FOUND
25
>>> 
~~~

These events are used for situations where the usage of strings wouldn't be interesting 
or ambiguous in some circumstances.

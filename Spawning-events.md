Handles that are mapped to events can spawn events inside objects. 

The code below clarifies better:

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> from untwisted.event import LOAD
>>> 
>>> dispatcher = Dispatcher()
>>> 
>>> def on_load(dispatcher, data):
...     cmd = data.split(' ')
...     dispatcher.drive(cmd.pop(0), cmd)
... 
>>> dispatcher.add_map(LOAD, on_load)
>>> 
~~~

Let us drive a LOAD event inside that dispatcher object.  

~~~python

>>> def on_add(dispatcher, args):
...     print 'Sum:', sum(map(int, args))
... 
>>> dispatcher.add_map('add', on_add)
>>> dispatcher.drive(LOAD, 'add 1 1 2')
Sum: 4
~~~

It creates a new handle named on_add and maps it to the event 'add'.


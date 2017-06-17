There will occur situations that it is necessary to pass addional information
to a handle that is called when an event occurs.  The example below examplifies:

~~~python
>>> from untwisted.event import DONE
>>> 
>>> dispatcher = Dispatcher()
>>> 
>>> def on_done(dispatcher, data, value):
...     print data, value
... 
>>> dispatcher.add_map(DONE, on_done, 100)
>>> dispatcher.drive(DONE, 'Tau')
Tau 100
>>> 
~~~

That example looks useless under a perspective but is enough to explain the feature. You'll find
yourself passing extra arguments to handles a lot of times in some applications. 
Notice that if you call the method drive with more arguments then you'll get an exception.

~~~python
>>> dispatcher.drive(DONE, 1000, 1200)
Traceback (most recent call last):
  File "/usr/lib/python2.7/site-packages/untwisted/dispatcher.py", line 34, in process_base
    seq = handle(self, *(args + data))
TypeError: on_done() takes exactly 3 arguments (4 given)
>>> 
~~~

When it is not known the number of arguments of the event then it is useful to implement the handle with.


~~~python
def on_event(dispatcher, *args):
    pass
~~~

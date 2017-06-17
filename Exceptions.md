When a given handle is called it will process the event arguments and eventually it may occur an exception inside the handle.
The event loop can't stop due to that exception being raised because it is advantageous under some perspectives
to keep the reactor processing other events. There will exist situations that it will not be advantageous to keep
the reactor processing a given list of handles for a given event, in that case there are specific exceptions
that can be raised to change the flow of the events it means avoiding some events to occur or having more
events to occur. So, in untwisted, the flow of the events can be controlled with a set of specific exceptions.

The way of how untwisted is used to model applications doesn't permit to catch exceptions as it is usually done.

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> dispatcher = Dispatcher()
>>> 
>>> def handle(dispatcher, x, y):
...     print x/y
... 
>>> dispatcher.add_map('div', handle)
>>> dispatcher.drive('div', 1, 2)
0
~~~

That's expected, what about if the event carried the values 1 and 0?

~~~python
>>> dispatcher.drive('div', 1, 0)
Traceback (most recent call last):
  File "/usr/lib/python2.7/site-packages/untwisted/dispatcher.py", line 34, in process_base
    seq = handle(self, *(args + data))
  File "<stdin>", line 2, in handle
ZeroDivisionError: integer division or modulo by zero
>>> 
~~~

When we call a function or class method that could throw an exception it is natural to use a try/except block
to catch the exceptioin then decide what to do based on the exception type. When modelling applications using
untwisted one would use the decorator handle_exception to catch exceptions that might happen from handle calls.

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> from untwisted.tools import handle_exception
>>> 
>>> dispatcher = Dispatcher()
>>> 
>>> @handle_exception(ZeroDivisionError)
... def handle(dispatcher, x, y):
...     print x/y
... 
>>> dispatcher.add_map('div', handle)
>>> 
~~~

The decorator handle_exception solves the problem of the unhandled exception. When spawning the 'div' event
with values that could cause an exception it will not be printed.

~~~python
>>> dispatcher.drive('div', 4, 2)
2
>>> dispatcher.drive('div', 1, 0)
>>> 
~~~

However, it is not the case that avoiding the exception of being printed is enough, it is important to have
other parts of the code being noticed of the exception. The decorator handle_exception turns an exception
that occured inside a handle into an event of the type (handle, exception).

~~~python
>>> def on_zero_division_error(dispatcher, excpt):
...     print 'The exception was thrown:', excpt
... 
>>> 
>>> dispatcher.add_map((handle, ZeroDivisionError), on_zero_division_error)
>>> dispatcher.drive('div', 1, 0)
The exception was thrown: integer division or modulo by zero
~~~

In the code above, the handle on_zero_division_error was defined to catch the exception ZeroDivisionError that
could occur inside the handle function that does the division of two numbers when the 'div' event occurs.
Using this approach it is possible to have one or more handles deciding what to do when an exception occurs at some
point of the program it increases extensibility and turns modelling of applications more succint and modular.

When handles are called on events, they aren't supposed to return a value that is advantaged by other parts
of the program unless it is explicitly defined using the mapcall decorator.

Consider the example below:

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> 
>>> dispatcher = Dispatcher()
>>> 
>>> def handle(dispatcher, x, y):
...     return x/y
... 
>>> dispatcher.add_map('div', handle)
>>> dispatcher.drive('div', 4, 2)
>>> 
~~~

Nothing happened as expected. It is possible to turn handle into an event by using the mapcall decorator.
So, when handle is processed then an event is processed which corresponds to the handle function. The
event carries the return value of the function handle. 

Using mapcall in the code above:

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> from untwisted.tools import mapcall
>>> 
>>> dispatcher = Dispatcher()
>>> 
>>> @mapcall(ZeroDivisionError)
... def handle(dispatcher, x, y):
...     return x/y
... 
>>> def on_handle(dispatcher, result):
...     print 'Div:', result
... 
>>> dispatcher.add_map('div', handle)
>>> dispatcher.add_map(handle, on_handle)
>>> dispatcher.drive('div', 2, 4)
Div: 0
>>> dispatcher.drive('div', 4, 2)
Div: 2
>>> 
~~~

The mapcall decorator receives arguments that correspond to exceptions that could be raised by the handle function.
The handle function is mapped to the event 'div', when 'div' happens handle is processed and its return value
is carried into an event whose value is the handle function. The code below maps the handle function that turned
into an event to the on_handle function.

~~~python
>>> dispatcher.add_map(handle, on_handle)
~~~

What about if an exception occurs inside handle function? 

~~~python
>>> dispatcher.drive('div', 1, 0)
>>> 
~~~

Well, the exception is automatically handled and turned into an event of the type:

~~~python
(handle, ZeroDivisionError)
~~~

Whose argment carried is a ZeroDivisionError instance. it is possible to define a handle to deal
with the exception that occured like it would be done using handle_exception decorator.

~~~python
>>> def on_zero_division_error(dispatcher, excpt):
...     print 'The exception was thrown:', excpt
... 
>>> dispatcher.add_map((handle, ZeroDivisionError), on_zero_division_error)
>>> dispatcher.drive('div', 1, 2)
Div: 0
>>> dispatcher.drive('div', 1, 0)
The exception was thrown: integer division or modulo by zero
>>> 
~~~

When using the mapcall decorator and an exception occurs inside a handle then there is no event that corresponds
to the handle return value but an event that corresponds to the exception that was raised.

It is interesting to notice that when using handle_exception or mapcall it could be possible to pass a set of
exceptions like:

~~~python
@mapcall(ZeroDivisionError, ValueError)
def handle(dispatcher):
    raise ValueError
~~~

The example below would turn into events all possible exceptions that occured inside handle.

~~~python
@mapcall(Exception):
def handle(dispatcher):
    raise ValueError

~~~

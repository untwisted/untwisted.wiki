Consider the code below, when handle0 is processed it binds handle1 to the event named 'event' but handle1 will be processed
just when 'event' happens again.

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> dispatcher = Dispatcher()
>>> from untwisted.dispatcher import Dispatcher
>>> 
>>> def handle1(dispatcher):    
...     print 'handle1'
... 
>>> def handle0(dispatcher):
...     dispatcher.add_map('event', handle1)
...     print 'handle0'
... 
>>> dispatcher = Dispatcher()
>>> dispatcher.add_map('event', handle0)
>>> dispatcher.drive('event')
handle0
>>> dispatcher.drive('event')
handle0
handle1
>>> 
~~~

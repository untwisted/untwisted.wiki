The dispatcher class is responsible by processing handles that are mapped to events. In order to get a 
clear picture of how implementing networking applications on top of untwisted it is needed to understand
the features of the Dispatcher class. There are other classes that inherit from Dispatcher and these are the
used ones to model applications.

A Dispatcher instance is an object that can hold a set of mappings of the type:

~~~
Dispatcher {
    m0 -> n0 -> m1 ...
    m1 ->  n1 -> ...
    .
    .
    .
}
~~~

The best way to grasp the behavior of Dispatcher objects is testing them in the python interpreter.

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> dispatcher = Dispatcher()
>>> dir(dispatcher)

['__class__', '__delattr__', '__dict__', '__doc__', '__format__', 
'__getattribute__', '__hash__', '__init__', '__module__', '__new__', 
'__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', 
'__str__', '__subclasshook__', '__weakref__', 'add_handle', 'add_map', 
'add_static_map', 'base', 'del_handle', 'del_map', 'del_static_map',
'drive', 'pool', 'process_base']
~~~

The methods add_map and del_handle are the most used ones. These methods are used to bind handles to events that
are related to the given Dispatcher object. 

As handles and events are related to objects, objects may be related between each other in some way. A given object
may change the state of other object then an event happens. The method drive of the Dispatcher class is used
to fire an event in the Dispatcher object. Once an event is fired in a given Dispatcher object then all handles associated
with that event will be processed. As mentioned before, events can carry arguments that better characterize the event,
the drive method permits to fire events with a given set of arguments associated to the event.

~~~python
>>> dispatcher.drive('RAINING', 'Brasil', 'Rio de Janeiro', 'Rio das ostras')
~~~

The above code spawns an event named 'RAINING' with three arguments that correspond to the country, state and city
that characterizes the event.

Events in untwisted can be all kind of python objects. Handles can be all kind of objects that are
callable.

~~~python
>>> def handle0(dispatcher, country, state, city):
...     print 'It is raining in %s, %s, %s' % (country, state, city)
... 
>>> dispatcher.add_map('RAINING', handle0)
~~~

The above code adds a mapping between the event 'RAINING' and the callback handle0. Now if the event 'RAINING'
occurs then the callback will be called with the arguments.

~~~python
>>> dispatcher.drive('RAINING', 'Brazil', 'Rio de janeiro', 'Rio das ostras')
It is raining in Brazil, Rio de janeiro, Rio das ostras
>>> 
~~~

Let us define a new callback and maps to the 'RAINING' event then check out what happens.

~~~python
>>> def handle1(dispatcher, country, state, city):
...     if country == 'Brazil' and \
...                state == 'Rio de janeiro' and \
...                         city == 'Rio das ostras':
...         print 'It is raining in hell'
... 
>>> dispatcher.add_map('RAINING', handle1)
>>> dispatcher.drive('RAINING', 'Brazil', 'Minas gerais', 'Belo horizonte')
It is raining in Brazil, Minas gerais, Belo horizonte
>>> dispatcher.drive('RAINING', 'Brazil', 'Rio de janeiro', 'Rio das ostras')
It is raining in Brazil, Rio de janeiro, Rio das ostras
It is raining in hell
>>> 
~~~

There is other way to add a mapping between an event and a handle to a Dispatcher object it is
using the xmap function. This function is merely a synonymous for add_map.

~~~python
>>> from untwisted.dispatcher import Dispatcher, xmap, spawn
>>> dispatcher = Dispatcher()
>>> 
>>> def on_alpha(dispatcher):
...     print 'Event ALPHA occured'
... 
>>> xmap(dispatcher, 'ALPHA', on_alpha)
>>> 
~~~

The reasons to use xmap function instead of add_map are aestheticals. 
The same occurs when firing events.

~~~python
>>> spawn(dispatcher, 'ALPHA')
Event ALPHA occured
>>> spawn(dispatcher, 'BETA', 'arg1', 'arg2', 'arg3')
>>> 
~~~

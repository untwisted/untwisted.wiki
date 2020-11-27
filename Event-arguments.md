Event arguments can be any kind of Python objects. There is also a distinction between 
event context arguments and handle context arguments. Events can carry as many arguments as necessary
to fully characterize the event itself.

Consider the example below.

~~~python
from untwisted.network import SuperSocket

def handle0(ssock, arg0, arg1, arg2, arg3):
    print('Handle0 args:', arg0, arg1, arg2, arg3)

def handle1(ssock, arg0, arg1):
    print('Handle0 args:', arg0, arg1)

ssock = SuperSocket()
ssock.add_map('Event', handle0, 'arg2', 'arg3')
ssock.add_map('Event', handle1)

ssock.drive('Event', 'arg0', 'arg1')
~~~

That would output.

~~~
Handle0 args: arg0 arg1 arg2 arg3
Handle0 args: arg0 arg1
~~~

Notice that the event 'Event' happens then the handles handle0 and handle1 are called with
different sequences of arguments. The first handle0 was mapped to 'Event' with extra arguments while
handl1 wasn't.
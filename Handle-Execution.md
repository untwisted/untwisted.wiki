When a SuperSocket instance is created, handles are binded to events and events happen then its corresponding
handles are called in the exact order that they were binded previously.

The example below better elucidates.

~~~python
from untwisted.network import SuperSocket

def handle0(ssock):
    print('Handle0')

def handle1(ssock):
    print('Handle1')

ssock = SuperSocket()
ssock.add_map('Event', handle0)
ssock.add_map('Event', handle1)
ssock.drive('Event')
~~~

Would output.

~~~
Handle0
Handle1
~~~

It is important to keep in mind that when a given event is spawned and handles are
binding other callbacks to the root event then these other handles wouldn't get called
along the initial chain of events. 

The example below would better clarify the scenary.

~~~python
from untwisted.network import SuperSocket

def handle1(ssock):
    print('Will be called in the second spawning.')

def handle0(ssock):
    print('Handling Event.')
    ssock.add_map('Event', handle1)

ssock = SuperSocket()
ssock.add_map('Event', handle0)
ssock.drive('Event')
~~~

Would output.

~~~python
Handling Event.
~~~

A second call to the ssock.drive method would execute both handl1 and handle0.

~~~python
ssock.drive('Event')
~~~

Would output.

~~~
Handling Event.
Will be called in the second spawning.
~~~
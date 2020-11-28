There will exist scenaries that a given handle shouldn't be called anymore. The SuperSocket class has
methods to unbind handles.

Consider the example.

~~~python
from untwisted.network import SuperSocket

def handle(ssock):
    print('This handle will no longer be processed.')
    ssock.del_map('Event', handle)

ssock = SuperSocket()
ssock.add_map('Event', handle)
ssock.drive('Event')
~~~

That would output.

~~~
This handle will no longer be processed.
~~~

After a second call it wouldn't be called.

It is possible to map more than a handle to a given event. The situation may be that
handles were mapped with different arguments each one. There is the method SuperSocket.del_all
that is used to unbind all handles off a given event.

~~~python
ssock.del_all('Event', handle)
~~~

The above call would unbind all maps where handle was associated with the event 'Event'. When maps
are deleted in the event chain it may not refrain handles from being called at all. The same situation
occurs when adding maps.

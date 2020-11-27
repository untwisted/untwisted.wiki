The SuperSocket class has methods that are common in two classes, these are Dispatcher and socket ones. 
The Dispatcher class path is defined in the module below.

~~~python
untwisted.dispatcher.Dispatcher
~~~

The socket class as known is in the standard module socket. 

The Dispatcher class is an event emitter, when a SuperSocket instance is created then it registers
itself in the untwisted reactor that will be listening for READ and WRITE events.

~~~python
from untwisted.network import SuperSocket
from untwisted import core

ssock = SuperSocket()
print(core.gear.base)

~~~

That would output.

~~~
{4: <untwisted.network.SuperSocket object at 0x7efd556df160>}
~~~

That basically means the socket is active in the readtor and its file descriptor is 4. It is important
to keep in mind that when a SuperSocket class is instantiated it creates a socket in non-blocking mode.
That basically means that the usual socket methods used in a normal socket shouldn't work as expected.

You can also create SuperSocket instances as below. You first define a normal socket then pass it as an argument
to the constructor of the SuperClass. The SuperSocket constructor takes care of setting it to the non-blocking mode on 
its own.

~~~python
from untwisted.network import SuperSocket
from socket import socket, AF_INET, SOCK_STREAM
from untwisted import core

nsock = socket(AF_INET, SOCK_STREAM)
ssock = SuperSocket(nsock)
~~~

Untwisted reactor is responsible for spawning only three events in the opened SuperSocket instances, these are
READ, WRITE and CLOSE. The CLOSE event happens when the socket is on an exception condition or in error.

When you make a call to SuperSocket.connect_ex then you expect some event corresponding to that call to happen. You would
expect a CONNECT event in case the connection succeeds or a CONNECT_ERR in case it fails. Untwisted reactor is not
responbile for spawning those events. Events like those are spawned by untwisted builtin extensions that are meant
to handle low level complexity of dealing with non-blocking sockets.

Untwisted extensions are meant to work over TCP/IP however you can implement your own extensions to handle
other types of connections.

When a socket is closed on the other end or you just decided you don't need to work with such a socket anymore then it is
time to unregister the super socket off the reactor. The method below is responsible for that.

~~~python
SuperSocket.destroy
~~~

That will take the SuperSocket instance off the reactor and it will no longer be scaled for writing or reading. The method above
will not close the underlying file descriptor though. It is necessary to make a call to the close method.

~~~python
SuperSocket.close
~~~

The way of how untwisted reactor scales a given SuperSocket for reading or writing it consists of checking whether
such a SuperSocket instance contains handles mapped to READ or WRITE event.  Untwisted has extensions for both
reading and writing data automatically from a given SuperSocket instance. It is important to keep in mind that
you will rarely be dealing with the builtin events READ or WRITE.

When a call to SuperSocket.connect_ex is made it doesn't mean some methods of SuperSocket instance will be available
since it is set on non-blocking mode.

There will exist scenaries where you want a handle mapped to an event to be executed just once.

~~~python
from untwisted.network import SuperSocket
from untwisted.event import LOAD

def handle(ssock):
    print('Executed just once!')

ssock = SuperSocket()
ssock.once(LOAD, handle)
ssock.drive(LOAD)
ssock.drive(LOAD)
~~~

That would output.

~~~python
Executed just once!
~~~


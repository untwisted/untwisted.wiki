Every Python object that can be used as a key in a dictionary is a valid event type. However when you are
developing extensions that encapsulate your application state in a given context it is a good idea to use a class
to define an event.

Like in.

~~~python

from untwisted.event import Event, CLOSE
from untwisted.network import SuperSocket

class HttpConnection:
    class RESPONSE(Event):
        pass

    def __init__(self, ssock):
        self.ssock = ssock
        # Code to treat the server response.
        # Code ...
        # When server closes.
        self.ssock.add_map(CLOSE, self.handle_close)

    def handle_close(self, ssock):
        # Code to check whether the response is ok.
        # Then spawn RESPONSE to mean a response arrived.
        self.ssock.drive(self.RESPONSE)

def handle_response(ssock):
    print('Server response arrived.')

ssock = SuperSocket()
HttpConnection(ssock)

ssock.add_map(HttpConnection.RESPONSE, handle_response)

ssock.drive(CLOSE)
~~~

That would output.

~~~
Server response arrived.
~~~

In the above example it inherits HttpConnection.RESPONSE from Event class to make a new event to model
the situation in which the server has sent the response then closed the connection.

You could use also strings however it may get messed up depending on the internet protocol
that you are working with unless you defined an specific format that differs from the internet protocol
specification.

Internet protocols obey a determined format, every message that is exchanged between two computers on a connection 
it reflects a possible changing of an application state. 

The central idea of untwisted in regard to the SuperSocket concept it consists of parsing internet protocol messages 
to extract meaningful information then generating events based on the data that was sent or received.

The so spoken approach consists of avoiding the prolixity of defining classes with dummy methods to be overriden.
Like in the protocol abstraction below.

~~~python
class HttpConnection:
    def __init__(self, ssock):
        self.ssock = ssock
        # Code here.
        pass

    def handle_close(self):
        # Code here.

~~~~

Then you would reuse that existing functionality with:

~~~python
class App(HttpConnection):
    def __init__(self, ssock):
        super(App, self).__init__(ssock)

    def handle_close(self, ssock):
        super(App, self).close(ssock)
        # My code.
~~~

In untwisted approach it is easier to extend and debug networking applications also creating abstractions for internet protocols.

Untwisted has a set of builtin events that are used in its core functionality. Such events have a polymorphical characteristic
in relation to its builtin and extern handle extensions.

Many internet protocol messages are formated based on a string delimiter for example. It allows the abstraction of a Terminator handle
extension that splits messages based on a delimiter. It would produce an event with a defined sequence of parameters. Such a common 
behavior allows reusability of handle extensons in many contexts.

Like in.

~~~python
from untwisted.event import Event, LOAD
from untwisted.network import SuperSocket

class Tokenizer:
    class FOUND(Event):
        pass
    def __init__(self, ssock, delim='\r\n'):
        self.ssock = ssock
        self.ssock.add_map(LOAD, self.handle_load)
        self.delim = delim

    def handle_load(self, ssock, data):
        chunks = data.split(self.delim)
        for ind in chunks:
            ssock.drive(self.FOUND, ind)

def handle_found(ssock, line):
    print('Line:', line)

ssock = SuperSocket()
tokenizer = Tokenizer(ssock)

ssock.add_map(Tokenizer.FOUND, handle_found)
ssock.drive(LOAD, 'add 1 1\r\nsub 1 1')
~~~

That would output.

~~~
Line: add 1 1
Line: sub 1 1
~~~

The above extension isn't complete to be used in real world code however it should serve as a mean of introducing yourself
on how to write extensions to be reused along your applications.

In the hypothetical scenary the extension so defined above could be reused with internet protocols whose messages are formated
based on a delimiter like IRC protocol.


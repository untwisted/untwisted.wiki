Untwisted coroutines are used from handles to stop code execution until a given event happens with some Dispatcher instance.

Let us play with untwisted coroutines from the interpreter.


~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> from untwisted.tools import coroutine
>>> from untwisted.event import get_event
>>> 
>>> @coroutine
... def handle(dispatcher):
...     value, = yield dispatcher, 'cond0'
...     print 'Value:', value
...     value, = yield dispatcher, 'cond1'
...     print 'Value:', value
...     value, = yield dispatcher, 'cond2'
...     print 'Value:', value
... 
>>> 
>>> dispatcher = Dispatcher()
>>> handle(dispatcher)
>>> dispatcher.drive('cond0', 10)
Value: 10
>>> dispatcher.drive('cond1', 20)
Value: 20
>>> dispatcher.drive('cond2', 30)
Value: 30
>>> dispatcher.drive('cond0', 40)
>>> 
~~~

The handle function receives a dispatcher instance then uses the yield statement to wait for
incoming events from the dispatcher instance. When the events occur then the code is processed.

A more complicated example would be:

~~~python
>>> from untwisted.dispatcher import Dispatcher
>>> from untwisted.tools import coroutine
>>> from untwisted.event import LOAD, DUMPED
>>> 
>>> @coroutine
... def handle(dispatcher, number):
...     print 'coroutine started!'
...     while True:
...         value, = yield dispatcher, LOAD
...         if value > number:
...             break
...     print 'number', number
...     print 'Value:', value
... 
>>> dispatcher = Dispatcher()
>>> dispatcher.add_map(DUMPED, handle)
>>> dispatcher.drive(DUMPED, 20)
coroutine started!
>>> dispatcher.drive(LOAD, 10)
>>> dispatcher.drive(LOAD, 15)
>>> dispatcher.drive(LOAD, 30)
number 20
Value: 30
>>> 
~~~

When the event DUMPED is processed then handle is processed and it waits for the event LOAD
to happen from the dispatcher instance. When the LOAD happens then it checks whether the value it carried
matches the condition if it matches then it breaks the while loop.

### A simple chat server (chat_server.py)

The chat server source that is listed below is a neat example of how coroutines can turn into a powerful tool.

~~~python
from untwisted.network import core, Spin, xmap
from untwisted.iostd import create_server, ACCEPT, CLOSE, lose
from untwisted.splits import Terminator
from untwisted.tools import coroutine

class ChatServer(object):
    def __init__(self, server):
        xmap(server, ACCEPT, self.handle_accept)
        self.pool = []

    @coroutine
    def handle_accept(self, server, client):
        Terminator(client, delim='\r\n')
        xmap(client, CLOSE, lambda client, err: self.pool.remove(client))

        client.dump('Type a nick.\r\nNick:')    
        client.nick, = yield client, Terminator.FOUND

        xmap(client, Terminator.FOUND, self.echo_msg)
        self.pool.append(client)

    def echo_msg(self, client, data):
        for ind in self.pool:
            if not ind is client:
                ind.dump('%s:%s\r\n' % (client.nick, data))

if __name__ == '__main__':
    server = create_server('', 1234, 5)
    ChatServer(server)
    core.gear.mainloop()
~~~

When clients connect to the server it asks for a nickname to be sent. The implementation uses untwisted coroutines
to wait for a Terminator.FOUND event to set the user's nickname to its corresponding Spin instance.

After the nick being set in the user socket instance then it maps the event Terminator.FOUND to the method echo_msg
that echoes any msg to other users.

**Testing**

Run the chat server with:

~~~
python chat_server.py
~~~

Connect from a telnet with:

~~~
telnet 'localhost' 1234
~~~

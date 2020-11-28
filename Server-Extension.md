The Server extension is used to set up servers. It fires ACCEPT, ACCEPT_ERR in case it occurs some error
when accepting a new connection.

~~~python
from untwisted.network import SuperSocket
from untwisted.event import ACCEPT, ACCEPT_ERR, LOAD, CLOSE
from untwisted.client import lose
from untwisted.server import Server
from untwisted.sock_reader import SockReader
from untwisted.sock_writer import SockWriter
from untwisted import core
from untwisted.core import die

def handle_accept(server, ssock):
    sockreader = SockReader(ssock)
    sockwriter = SockWriter(ssock)
    ssock.add_map(LOAD, handle_load)
    ssock.add_map(CLOSE, handle_close)

    ssock.dump(b'Welcome!\r\n\r\n')
    print('New connection arrived.')

def handle_load(ssock, data):
    print('Client sent:', data)

def handle_accept_err(ssock, err):
    print('Error occurred!')

def handle_close(ssock, err):
    print('Client closed.')
    lose(ssock)
    die()

ssock_server = SuperSocket()
ssock_server.bind(('0.0.0.0', 1234))
ssock_server.listen(5)
Server(ssock_server)

ssock_server.add_map(ACCEPT, handle_accept)
ssock_server.add_map(ACCEPT_ERR, handle_accept_err)

core.gear.mainloop()
~~~

The piece of code above creates a server socket then binds handle_accept to the event ACCEPT
that is spawned by the Server extension. When a new client connection arises it installs SockReader
and SockWriter extensions in it. It also maps handle_load to LOAD and handle_close to CLOSE.

When CLOSE event happens it means the client has just closed its socket then the reactor is stopped
and the client SuperSocket is no longer processed by the reactor.

~~~python
ssock_server.bind(('0.0.0.0', 1234))
ssock_server.listen(5)
~~~

The above statements just bind the server to a local address and port and set up a backlog of 5. In order
to test the above code it is possible to start a telnet connection on port 1234 as below.

~~~
telnet localhost 1234
~~~

Whatever data is sent through that telnet session it will be printed out on the server side.
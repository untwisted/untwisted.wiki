Untwisted provides helper functions to easy setting up clients and servers. It would be cumbersome to go 
through all the necessary steps to set up a client or a server.

The below example shows how to proceed when creating a client.

~~~python
from untwisted.event import CONNECT, CONNECT_ERR, LOAD, CLOSE
from untwisted.client import create_client, lose
from untwisted import core
from untwisted.core import die

def handle_connect(ssock):
    ssock.add_map(LOAD, handle_load)
    ssock.add_map(CLOSE, handle_close)

    ssock.dump(b'BAR\r\n\r\n')
    print('The ssock is connected.')

def handle_connect_err(ssock, err):
    print('Failed to connect.', err)

def handle_load(ssock, data):
    print('Received:', data)

def handle_close(ssock, err):
    print('Server closed.')
    die()

ssock = create_client('httpbin.org', 80)
ssock.add_map(CONNECT, handle_connect)
ssock.add_map(CONNECT_ERR, handle_connect_err)
core.gear.mainloop()
~~~

The example makes usage of create_client that automatically installs SockReader, SockWriter extension and
also destroys the socket when the connection is down. It basically returns a SuperSocket instance with
all necessary extensions already binded.

There is also a helper function for servers. The example below shows its suage.

~~~python
from untwisted.server import create_server
from untwisted.event import ACCEPT, LOAD
from untwisted import core

class EchoServer:
    def __init__(self, server):
        server.add_map(ACCEPT, lambda server, con: 
                     con.add_map(LOAD, lambda con, data: con.dump(data)))

if __name__ == '__main__':
    EchoServer(create_server('0.0.0.0', 1234, 5))
    core.gear.mainloop()
~~~

The previous example merely sets up an echo server. When a new connection arises it automatically
installs all necessary extensions to read and write through the socket. 

There is no need to take care when the connection is down as well. It automatically unregisters the 
SuperSocket instance off the reactor.
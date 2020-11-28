The Client extension is a handle that abstracts the complexity of dealing with non-blocking sockets. It is meant to spawn
two events CONNECT or CONNECT_ERR.

When a SuperSocket instance has a call to its method connect_ex it will attempt to connect to a host, if it succeds then a CONNECT event
is spawned, if it fails then a CONNECT_ERR is spawned.

~~~python
from untwisted.network import SuperSocket
from untwisted.event import CONNECT, CONNECT_ERR
from untwisted.client import Client
from untwisted import core

def handle_connect(ssock):
    print('The ssock is connected.')

def handle_connect_err(ssock, err):
    print('Failed to connect.', err)

ssock0 = SuperSocket()
Client(ssock0)
ssock0.connect_ex(('localhost', 443))
ssock0.add_map(CONNECT, handle_connect)
ssock0.add_map(CONNECT_ERR, handle_connect_err)

ssock1 = SuperSocket()
Client(ssock1)

ssock1.connect_ex(('www.google.com.br', 443))
ssock1.add_map(CONNECT, handle_connect)
ssock1.add_map(CONNECT_ERR, handle_connect_err)

core.gear.mainloop()

~~~

The above example instantiates two SuperSocket instances and attempt to make a connection
to localhost on port 447 and to www.google.com.br also on port 443. Obviously if you aren't
running an webserver locally on port 443 then you'll get a CONNECT_ERR event.

When the previous code is run it outputs here.

~~~python
Failed to connect. 111
The ssock is connected.
~~~

The Client extension serves on the purpose of merely spawning these two events, in order to send and receive
data it is necessary to use other extensions. The Client extension so explained above doesn't work on SSL connections.
For dealing with SSL connections it is necessary to use ClientSSL. 

The port 443 was chosen on the purpose to emphasize the fact that Client would work to detect a connection on SSL 
connections but wouldn't work correctly in many other possible scenaries of SSL connections.

Using the actual knowledge it is possible to implement a fairly simple port scanner.

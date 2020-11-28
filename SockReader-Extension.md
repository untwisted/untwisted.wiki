The SockReader extension is used to spawn three events LOAD, RECV_ERR and CLOSE. The SockReader extension abstracts
the complexity of receiving data on a non-blocking socket away.

~~~python
from untwisted.network import SuperSocket
from untwisted.event import CONNECT, CONNECT_ERR, LOAD, CLOSE
from untwisted.client import Client, lose
from untwisted.sock_reader import SockReader
from untwisted import core
from untwisted.core import die

def handle_connect(ssock):
    sockreader = SockReader(ssock)
    ssock.add_map(LOAD, handle_load)
    ssock.add_map(CLOSE, handle_close)

    sent = ssock.send(b'FOO!\r\n\r\n')
    print('The ssock is connected.')
    print('It was sent bytes:', sent)

def handle_connect_err(ssock, err):
    print('Failed to connect.', err)

def handle_load(ssock, data):
    print('Received:', data)

def handle_close(ssock, err):
    print('Server closed.')
    lose(ssock)
    die()

ssock = SuperSocket()
Client(ssock)
ssock.connect_ex(('httpbin.org', 80))
ssock.add_map(CONNECT, handle_connect)
ssock.add_map(CONNECT_ERR, handle_connect_err)

core.gear.mainloop()
~~~

That would output.

~~~
The ssock is connected.
It was sent bytes: 8
Received: b'HTTP/1.1 400 Bad Request\r\nServer: awselb/2.0\r\nDate: Sat, 28 Nov 2020 01:54:07 GMT\r\n
Content-Type: text/html\r\nContent-Length: 122\r\nConnection: close\r\n\r\n<html>\r\n<head><title>400 
Bad Request</title></head>\r\n<body>\r\n<center><h1>400 Bad Request</h1>
</center>\r\n</body>\r\n</html>\r\n'

Server closed.
~~~

The above example connects to httpbin.org on port 80 then sends a bad HTTP request. The server
responds then it closes the connection. 

When the server closes the handle_close function is called it destroys the socket with lose function 
then stops the reactor by making a call to die function.

In the handle_connect it is installed the extension SockReader it simplifies working with non-blocking
sockets in untwisted. Its job is to read data off its SuperSocket instance and check when connection is closed.
Whenever it attempts to read data off a socket and an error occurs it spawns RECV_ERR.

Notice the line where it sends the bad request.

~~~python
    sent = ssock.send(b'FOO!\r\n\r\n')
~~~

The socket is in non bocking mode it will attempt to send as many bytes as possible then it returns how many bytes
were sent. That is not the best manner of sending data through a socket since you would need to keep track when it failed 
to send your data entirely. There is the SockWriter extension that automatically does that for you.


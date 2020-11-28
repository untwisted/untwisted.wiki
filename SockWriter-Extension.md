The SockWriter extension is used to send data through a SuperSocket instance. It installs two methods to the SuperSocket instance.

This is used to dump strings.

~~~python
SuperSocket.dump
~~~

This one to dump files. You just pass the file descriptor number.

~~~python
SuperSocket.dumpfile
~~~

The example shows its usage.

~~~python
from untwisted.network import SuperSocket
from untwisted.event import CONNECT, CONNECT_ERR, LOAD, CLOSE, DUMPED
from untwisted.client import Client, lose
from untwisted.sock_reader import SockReader
from untwisted.sock_writer import SockWriter
from untwisted import core
from untwisted.core import die

def handle_connect(ssock):
    sockreader = SockReader(ssock)
    sockwriter = SockWriter(ssock)
    ssock.add_map(LOAD, handle_load)
    ssock.add_map(CLOSE, handle_close)

    ssock.dump(b'BAR\r\n\r\n')
    ssock.add_map(DUMPED, handle_dumped)
    print('The ssock is connected.')

def handle_dumped(ssock):
    print('All data was sent.')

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
All data was sent.
Received: b'HTTP/1.1 400 Bad Request\r\nServer: awselb/2.0\r\nDate: Sat, 28 Nov 2020 02:06:36 GMT\r\n
Content-Type: text/html\r\nContent-Length: 122\r\nConnection: close\r\n\r\n<html>\r\n<head><title>
400 Bad Request</title></head>\r\n<body>\r\n<center><h1>400 Bad Request</h1></center>\r\n</body>\r\n</html>\r\n'

Server closed.
~~~

The SockWriter extension is installed when the SuperSocket is connected then the dump method becomes available to be used
from the SuperSocket instance. The dump method handles the complexity of sending data on non blocking mode. 
When your data was fully sent it spawns a DUMPED event.

The SockWriter extension also spawns CLOSE depending on the circumstance. The DUMP event may be used to determin
whether data was fully sent in case a suddenly CLOSE happens.


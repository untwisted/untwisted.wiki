As it happens with non secure connection, SSL connections can be created with no cumbersome steps. 

The example below shows a simple HTTPS request maker.

~~~python

from untwisted.event import SSL_CONNECT, SSL_CONNECT_ERR, LOAD, CLOSE
from untwisted.client import create_client_ssl, lose
from untwisted import core
from untwisted.core import die

def handle_connect(ssock, host):
    ssock.add_map(LOAD, handle_load)
    ssock.add_map(CLOSE, handle_close)

    ssock.dump(b"GET / HTTP/1.0\r\nHost: %s\r\n\r\n" % host.encode('utf8'))
    print('The ssock is connected.')

def handle_connect_err(ssock, err):
    print('Failed to connect.', err)

def handle_load(ssock, data):
    print('Received:', data)

def handle_close(ssock, err):
    print('Server closed.')
    die()

host = 'www.google.com.br'
ssock = create_client_ssl(host, 443)
ssock.add_map(SSL_CONNECT, handle_connect, host)
ssock.add_map(SSL_CONNECT_ERR, handle_connect_err)
core.gear.mainloop()
~~~

Running that you would get some response. The create_client_ssl simplifies the working
with SSL connections. It automatically sets up all necessary extensions to use the connections
in non blocking mode.

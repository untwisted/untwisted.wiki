The SockReaderSSL extension works alike SockReader but for secure connections. It spawns LOAD, SSL_RECV_ERR or CLOSE.

The example below shows its usage.

~~~python
from untwisted.event import SSL_CONNECT, SSL_CONNECT_ERR, \
SSL_CERTIFICATE_ERR, LOAD, CLOSE
from untwisted.client import ClientSSL
from untwisted.sock_reader import SockReaderSSL
from untwisted import core
from untwisted.core import die
from untwisted.network import SSL
from socket import socket, AF_INET, SOCK_STREAM
import ssl

def handle_connect(con):
    SockReaderSSL(con)
    con.add_map(LOAD, handle_load)
    con.send(b'FOO\r\n\r\n')
    print('Connected !')

def handle_load(con, data):
    print('Received:', data)

sock    = socket(AF_INET, SOCK_STREAM)
context = ssl.create_default_context()
con     = SSL(context.wrap_socket(sock, 
do_handshake_on_connect=False, 
server_hostname='www.google.com.br'))

ClientSSL(con)

down_connection = lambda con, err: die(err)
con.add_map(SSL_CONNECT, handle_connect)
con.add_map(SSL_CONNECT_ERR, down_connection)
con.add_map(SSL_CERTIFICATE_ERR, down_connection)
con.add_map(CLOSE, down_connection)

con.connect_ex(('www.google.com.br', 443))
core.gear.mainloop()
~~~

The above example shows how to use SockReader it is cumbersome to setup SSL connections manually. There is
create_client_ssl helper function from untwisted.client module that turns it simpler.

The previous example just connects to www.google.com.br then sends a broken request. It will print a bad response.
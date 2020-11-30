The SockReaderSSL extension works alike SockReader but for secure connections. It spawns LOAD, SSL_RECV_ERR or CLOSE.

The example below shows its usage.

~~~python
from untwisted.event import SSL_CONNECT, SSL_CONNECT_ERR, \
SSL_CERTIFICATE_ERR, LOAD, CLOSE
from socket import socket, AF_INET, SOCK_STREAM
from untwisted.network import SuperSocketSSL
from untwisted.sock_reader import SockReaderSSL
from untwisted.client import ClientSSL, lose
from untwisted.core import die
from untwisted import core
import ssl

def handle_close(con, err):
    print('Closed:', err)
    lose(con)
    die()

def handle_connect(con):
    SockReaderSSL(con)
    con.add_map(CLOSE, handle_close)
    con.add_map(LOAD, handle_load)

    con.send(b'FOO\r\n\r\n')
    print('Connected !')

def handle_load(con, data):
    print('Received:', data)

def handle_connect_err(con, err):
    print('Connection refused.')
    die()

def handle_certificate_err(con, err):
    print('Certificate rr.')
    die()

if __name__ == '__main__':
    sock    = socket(AF_INET, SOCK_STREAM)
    context = ssl.create_default_context()

    wrap = context.wrap_socket(sock, do_handshake_on_connect=False, 
    server_hostname='www.google.com.br')
    
    con = SuperSocketSSL(wrap)
    ClientSSL(con)

    con.add_map(SSL_CONNECT, handle_connect)
    con.add_map(SSL_CONNECT_ERR, handle_connect_err)
    con.add_map(SSL_CERTIFICATE_ERR, handle_certificate_err)
    
    con.connect_ex(('www.google.com.br', 443))
    core.gear.mainloop()    
~~~

The above example shows how to use SockReader it is cumbersome to setup SSL connections manually. There is
create_client_ssl helper function from untwisted.client module that turns it simpler.

The previous example just connects to www.google.com.br then sends a broken request. It will print a bad response.
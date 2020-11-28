Untwisted provides a ClientSSL extension to deal with SSL connections. The ClientSSL extension works alike the Client one. It is meant
to abstract away complexity when working with sockets in non blocking mode.

The ClientSSL spawns three events SSL_CONNECT, SSL_CONNECT_ERR and SSL_CERTIFICATE_ERR. The SSL_CERTIFICATE_ERR happens
when there is some issue with your ssl certificate.

~~~python
from untwisted.client import ClientSSL, SSL_CONNECT, SSL_CONNECT_ERR, \
SSL_CERTIFICATE_ERR
from untwisted import core
from untwisted.core import die
from untwisted.network import SSL
from socket import socket, AF_INET, SOCK_STREAM
import ssl

def on_connect(con):
    print('Connected !')
    die()

sock    = socket(AF_INET, SOCK_STREAM)
context = ssl.create_default_context()
con     = SSL(context.wrap_socket(sock, 
do_handshake_on_connect=False, server_hostname='www.google.com.br'))
ClientSSL(con)

con.add_map(SSL_CONNECT, on_connect)
con.add_map(SSL_CONNECT_ERR, lambda con, err: die(err))
con.add_map(SSL_CERTIFICATE_ERR, lambda con, err: die(err))

con.connect_ex(('www.google.com.br', 443))
core.gear.mainloop()
~~~

The above code shows the ClientSSL usage, it is slightly cumbersome. There are helper functions to set up
SSL connections alike with non secure connections. The above code merely connects to www.google.com.br.

It would output.

~~~
Connected !
~~~

Then it stops the reactor. The SSL is a SuperSocket that is used for SSL connections. It works alike SuperSocket
in non secure connections.

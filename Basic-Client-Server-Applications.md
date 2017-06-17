### A simple Client (is_up.py)

Let us think of a minimal application that receives from the command line two arguments, TCP server address and port number.
Once the arguments are provided then the application tries to connect to the server then either notifies success or failure.

So, it is time to implement the code to do the basic imports at the beginning of the file.

~~~python
from untwisted.network import core, Spin, xmap, die

~~~    

That line imports the core module that holds an instance of the gear class that corresponds to untwisted
reactor.  The xmap function is basically the same as Spin.add_map method.
The die function stops the reactor from processing file descriptors.

It is now time to import the basic handles and events that will be used in the application.

~~~python
from untwisted.iostd import Client, CONNECT, CONNECT_ERR
import errno

~~~

The Client handle is a class that spawns the events CONNECT and CONNECT_ERR. The Client handle
will be attached to the Spin instance to process the events to notify other handles of the connection
status.

Implementing a function named create_connection that will instantiate a Spin instance then
bind handles on the events.

~~~python
def create_connection(addr, port):
    con = Spin()
    Client(con)
~~~

The Client handle will process either CONNECT or CONNECT_ERR events that corresponds to the socket status.
Now, it is time to create the handles for these events.

~~~python

def on_connect(con, addr, port):
    print 'Connected to %s:%s !' % (addr, port)

def on_connect_err(con, err, addr, port):
    print "Failed to connect to %s:%s, errcode " % (addr, port), errno.errorcode[err]
~~~

Once the handles are implemented, it is time to map the events in the create_connection function.

~~~python
    xmap(con, CONNECT, on_connect, addr, port)
    xmap(con, CONNECT_ERR, on_connect_err, addr, port)
    xmap(con, CONNECT, lambda con: die())
    xmap(con, CONNECT_ERR, lambda con, err: die())
~~~

The event CONNNECT only carries one argument that is the Spin instance, at the code above it adds other two arguments
to be passed to the on_connect handle, the arguments are addr and port. The same occurs with CONNECT_ERR
event that carries two arguments, they are the Spin instance and the err value that is an integer whose meaning
is defined in the errno module. The die function is used to stop the reactor from processing the file descriptors.

The game is almost won, now! It is time to connect the socket to the addr and port. In the create_connection function
just add the line.

~~~python
    con.connect_ex((addr, port))
~~~

The method connect_ex is used instead of the connect.

Let us implement the code that gets the addr and the port number.

~~~
if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('-a', '--addr', help='Address')
    parser.add_argument('-p', '--port', type=int, help='Port')
    args = parser.parse_args()
    create_connection(args.addr, args.port)
~~~

If we run the code it wouldn't work as expected because we need to execute the untwisted mainloop.
So, we just add the statement below at the bottom of the file.

~~~
    core.gear.mainloop()
~~~

The complete source code is listed below.

~~~python
from untwisted.network import core, Spin, xmap, die
from untwisted.iostd import Client, CONNECT, CONNECT_ERR
import errno

def on_connect(con, addr, port):
    print 'Connected to %s:%s !' % (addr, port)

def on_connect_err(con, err, addr, port):
    print "Failed to connect to %s:%s, errcode " % (addr, port), errno.errorcode[err]

def create_connection(addr, port):
    con = Spin()
    Client(con)
    xmap(con, CONNECT, on_connect, addr, port)
    xmap(con, CONNECT_ERR, on_connect_err, addr, port)
    xmap(con, CONNECT, lambda con: die())
    xmap(con, CONNECT_ERR, lambda con, err: die())
    
    con.connect_ex((addr, port))

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('-a', '--addr', help='Address')
    parser.add_argument('-p', '--port', type=int, help='Port')
    args = parser.parse_args()

    create_connection(args.addr, args.port)
    core.gear.mainloop()
~~~

Saving that as a file named is_up.py and testing we would get.

~~~python
[tau@lambda extra]$ python2 is_up.py -a www.google.com.br -p 90
Failed to connect to www.google.com.br:90, errcode  ETIMEDOUT
[tau@lambda extra]$ python2 is_up.py -a www.google.com.br -p 80
Connected to www.google.com.br:80 !
~~~

### Msg Server (msg_server.py)

It is the implementation of a simple msg server that receives connections then prints
whatever data the clients send. The application is listed below.

~~~python
from untwisted.network import xmap, Spin, core
from untwisted.iostd import Server, Stdout, Stdin, lose, ACCEPT, LOAD, CLOSE
from socket import socket, AF_INET, SOCK_STREAM
import sys

def setup(server, con):
    Stdin(con)
    Stdout(con)
    xmap(con, CLOSE, lambda con, err: lose(con))
    xmap(con, LOAD, lambda con, data: sys.stdout.write('%s\r\n' % data))

if __name__ == '__main__':    
    from optparse import OptionParser

    parser   = OptionParser()
    parser.add_option("-a", "--addr", dest="addr",
                      metavar="string", default='0.0.0.0')
                  
    parser.add_option("-p", "--port", dest="port",
                      type="int", default=1234)

    parser.add_option("-b", "--backlog", dest="backlog",
                      type="int", default=5)

    (opt, args) = parser.parse_args()
    sock   = socket(AF_INET, SOCK_STREAM)
    server = Spin(sock) 
    server.bind((opt.addr, opt.port))
    server.listen(opt.backlog)
    Server(server)
    
    xmap(server, ACCEPT, setup)
    
    core.gear.mainloop()
~~~

The lines listed below are responsible by creating a socket then wrapping it with the Spin class.

~~~python
    sock   = socket(AF_INET, SOCK_STREAM)
    server = Spin(sock) 
~~~

It just calls the method bind and listen as usually it is used when dealing with socket servers.

~~~python
    server.bind((opt.addr, opt.port))
    server.listen(opt.backlog)
~~~

In the code below it installs the handle Server that spawns the events ACCEPT, ACCEPT_ERR. The ACCEPT one
means that a new connection has arrived.

~~~python
    Server(server)
    xmap(server, ACCEPT, setup)
~~~

The setup function is called when a new connection has arrived, it installs the basic built in handles
Stdin and Stdout, these deal with sending and receiving data.


~~~python
def setup(server, con):
    Stdin(con)
    Stdout(con)
    xmap(con, CLOSE, lambda con, err: lose(con))
    xmap(con, LOAD, lambda con, data: sys.stdout.write('%s\r\n' % data))
~~~

In the setup the line below maps the event CLOSE to the lambda that calls the function lose. The
function lose is used to close the connection and unregister the socket from the reactor.

~~~python
    xmap(con, CLOSE, lambda con, err: lose(con))
~~~

The line below just maps the event LOAD that is spawned by the handle Stdin to a lambda that writes
to stdout.

~~~python
    xmap(con, LOAD, lambda con, data: sys.stdout.write('%s\r\n' % data))
~~~

Saving the file as msg_server.py and running it with:

~~~
python2 msg_server.py -a '0.0.0.0' -p 1235 -b 50
~~~

Then connecting from a telnet with:

~~~
telnet localhost 1235
~~~

You'll get all the text that was sent from the telnet printed in the msg server window.

### Msg Client (msg_client.py)

This is the counter part of the msg server application. The program listed below
is using essentially the basic features of the msg_server.py one.

~~~python
from untwisted.network import xmap, Spin, core
from untwisted.iostd import Client, Stdout, Stdin, CONNECT, DUMPED
from socket import socket, AF_INET, SOCK_STREAM
from untwisted.core import die

def setup(con, msg):
    Stdout(con)
    Stdin(con)
    con.dump(msg)
    xmap(con, DUMPED, lambda con: die('Msg dumped!'))

def create_connection(addr, port, msg):
    sock = socket(AF_INET, SOCK_STREAM)
    con  = Spin(sock)

    Client(con)
    con.connect_ex((addr, port))
    xmap(con, CONNECT, setup, msg)

if __name__ == '__main__':
    from optparse import OptionParser

    parser   = OptionParser()
    parser.add_option("-a", "--addr", dest="addr",
                      metavar="string", default='localhost')
                  
    parser.add_option("-p", "--port", dest="port",
                      type="int", default=1234)

    parser.add_option("-m", "--msg", dest="msg",
                      metavar="string")

    (opt, args) = parser.parse_args()
    create_connection(opt.addr, opt.port, opt.msg)
    core.gear.mainloop()
~~~

The line below merely dumps the message that was specified by the user through the socket. The Stdin
handle monkey patch the method dump.

~~~python
    con.dump(msg)
~~~

When all the data was sent then Stdin handle spawns the event DUMPED in the Spin instance that it was
added to.

~~~
    xmap(con, DUMPED, lambda con: die('Msg dumped!'))
~~~

When the event dumped happens then it calls die to stop the reactor then prints a msg on the screen.

Place the source code above inside a file named msg_client.py then run the msg_server.py with:

~~~
python2 msg_server.py -a '0.0.0.0' -p 1235 -b 50
~~~

It is possible to send messages to the msg_server.py instance by running msg_client.py with.

~~~
python2 msg_client.py -a 'localhost' -p 1234 -m 'it is gonna be cool'
~~~

### Echo Server (echo_server.py)

The example below shows a simple echo server application that uses the shorthand function create_server.
Such a function instantiates a Spin instance and installs the basic handles in the server socket
and in the new incoming connection sockets. 

~~~python
from untwisted.network import Spin, xmap, core
from untwisted.iostd import create_server, ACCEPT, LOAD

class EchoServer(object):
    def __init__(self, server):
        xmap(server, ACCEPT, lambda server, con: 
                     xmap(con, LOAD, lambda con, data: con.dump(data)))

if __name__ == '__main__':
    EchoServer(create_server('0.0.0.0', 1234, 5))
    core.gear.mainloop()
~~~

Consider the line:

~~~python
        xmap(server, ACCEPT, lambda server, con: 
                     xmap(con, LOAD, lambda con, data: con.dump(data)))
~~~

That basically adds a mapping LOAD -(str:data)-> print to the con object that corresponds
to the new connection. When the event LOAD happens in one of the cliet connections then it dumps back
the data that was received.

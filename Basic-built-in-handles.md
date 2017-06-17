It is needed some built-in handles to get the usefulness of the Spin instances, these handles are responsible
by spawning more specific events. The reactor spawns just two events READ and WRITE, the remaining ones
that correspond to CLOSE, CONNECT_ERR, CLOSE_ERR, ACCEPT, ACCEPT_ERR are spawned by these built-in handles.

**Built-in TCP/IP handles**

~~~python
untwisted.iostd.Client
untwisted.iostd.Stdin
untwisted.iostd.Stdout
Untwisted.iostd.Server
~~~

The Client class is a handle that spawns the events CONNECT or CONNECT_ERR. In diagram it is equivalent to:

~~~
WRITE -> Client -(), (int:err)-> *{CONNECT, CONNECT_ERR}
~~~

That basically means that if CONNECT is processed then CONNECT_ERR will not be processed and that if 
CONNECT_ERR then CONNECT will not be processed and that CONNECT or CONNECT_ERR will be processed just once.

The Stdin handle is used to send data through a socket asynchronously. It basically monkey patch
a method in a given Spin instance that is used to send data through the socket. The Stdin
handle can spawn the event CLOSE as well.

The Stdout handle spawns the event LOAD that carries the data that was read from the socket. It may
spawns CLOSE, RECV_ERR as well.

~~~
READ -> Stdout -(str:data), (int:err)-> {LOAD, **CLOSE}
~~~

The symbols ** at the left of the event CLOSE means that if CLOSE is processed then
the handle Stdout will no more process other events. So, once CLOSE is processed the event LOAD
will no more be processed.

That basically means that when the handle Stdout is processed then the event LOAD may be processed
and it carries the data that was read from the Spin instance that is a socket. If the CLOSE event
occurs it means the connection is down and the value err corresponds to the error that occured. The
err value should be in the python module errno.errorcode.

The Server handle is responsible by spawning the events ACCEPT or ACCEPT_ERR

~~~
READ -> Server -(Spin:client), (int:err)-> {ACCEPT, ACCEPT_ERR}

~~~

That means when a server socket got a client connected the Server handle will accept the connection
then process the ACCEPT event, if it fails then it processes ACCEPT_ERR.

The module untwisted.event contains some events that are using along untwisted core tools.
These events are of common usage by untwisted extensions.

~~~python
READ

WRITE

ERROR

DESTROY

CLOSE

ACCEPT

CONNECT

CONNECT_ERR

LOAD

DUMPED

RECV_ERR

SEND_ERR

ACCEPT_ERR

READ_ERR

DUMPED_FILE

CLOSE_ERR

DONE

TIMEOUT

SSL_SEND_ERR

SSL_RECV_ERR        

SSL_CERTIFICATE_ERR 

SSL_CONNECT_ERR     

SSL_CONNECT         
~~~

When creating a new event it is good practice to keep the event inside the extension class that it is
spawned from. 

Like in.

~~~python
class Extension:
    class MyEvent:
        pass

    def __init__(self, ssock):
        pass
~~~

The above approach avoids event name collision when doing imports. It is also less confusing.
When events occur in a SuperSocket instance they will generally carry some information about the event itself. 
It will also carry extra information to characterize the context in which a given handle was binded to such an event.

Consider the example below to better absorb the above observation.

~~~python
from untwisted.network import SuperSocket

def handle_response(ssock, data):
    version, code, reason = data.split(' ', 2)
    ssock.drive(code, version, reason)

def handle_success(ssock, version, reason):
    print('200 was spawned!')
    print('Version:', version)
    print('Reason:', reason)

RESPONSE = 0
ssock = SuperSocket()
ssock.add_map(RESPONSE, handle_response)
ssock.add_map('200', handle_success)

ssock.drive(RESPONSE, 'HTTP/1.1 200 OK')
~~~

That would output.

~~~
200 was spawned!
Version: HTTP/1.1
Reason: OK
~~~

The above example defines two handles, handle_response is an extension also because it spawns an event when called and handle_success
is a simple handle that prints out the event arguments. 

When the event RESPONSE is spawned it sends the string 'HTTP/1.1 200 OK' as an argument. 
Every handle that is binded to RESPONSE will be called and that string will be sent as an argument for the
event.

In the handle_response function it tokenizes the string into three chunks. The first resulting string becomes an event
that in the context could be a HTTP status code and the two remaining chunks become the event arguments.

In the previous example when an event RESPONSE is sent with 'HTTP/2.0 400 Bad Request' as argument then
handle_response function will be called and the event '400' will happen but there is no handle binded to such an event.

~~~python
ssock.drive(RESPONSE, 'HTTP/2.0 400 Bad Request')
~~~

Let us turn make it more complex to make it simpler.

~~~python
from untwisted.network import SuperSocket

RESPONSE = 0
def handle_response(ssock, data):
    version, code, reason = data.split(' ', 2)
    ssock.drive(code, version, reason)

def handle_success(ssock, version, reason, url):
    print('200 was spawned!')
    print('Version:', version)
    print('Reason:', reason)
    print('Request Path:', url)

ssock = SuperSocket()
ssock.add_map(RESPONSE, handle_response)
ssock.add_map('200', handle_success, 'https://github.com/iogf/eacc')

ssock.drive(RESPONSE, 'HTTP/1.1 200 OK')
~~~

In the previous example the handle_success will be called with four arguments. The first three
are the SuperSocket instance where it happened, the version, reason. The url parameter is in regard
to the context in which handle_success was binded.

So there is a subtle distinction to be made when events happen and handles are called. An event carries
arguments and these arguments are either event context arguments or handle context arguments. The handle context arguments
are appended to the end of the event context arguments.

Get yourself in the scenary where you need to have a handle executed when an HTTP response 200 happens and the
HTTP version is HTTP/1.0 but you also need a different handle to be executed when the HTTP version is HTTP/1.1. 

The obvious solution would be to rewrite handle_success to check the version and execute the callback manually. However that
is not the best thing to be made. 

For instance.

~~~python
from untwisted.network import SuperSocket

RESPONSE = 0
def handle_response(ssock, data):
    version, code, reason = data.split(' ', 2)
    ssock.drive(code, version, reason)
    ssock.drive((code, version), version, reason)

def handle_success0(ssock, version, reason):
    print('Handle 0 executed..')

def handle_success1(ssock, version, reason):
    print('Handle 1 executed..')

ssock = SuperSocket()
ssock.add_map(RESPONSE, handle_response)
ssock.add_map(('200', 'HTTP/1.0'), handle_success0)
ssock.add_map(('200', 'HTTP/1.1'), handle_success1)

ssock.drive(RESPONSE, 'HTTP/1.1 200 OK')
ssock.drive(RESPONSE, 'HTTP/1.0 200 OK')
~~~

That would output.

~~~python
Handle 1 executed..
Handle 0 executed..
~~~

In the above example it is generated two events from handle_response, the first one is the HTTP response code
and the second one is the combination of the RESPONSE event arguments that is code and version.

You can combine objects inside an extension to produce new events to model your applications with less prolixity
and more reusability. In the above solution it would allow you to have handles mapped to an HTTP status 
code 200 whose version varies.

The obvious manner would be checking manually the handle_success version parameter awith a if/else. The if/else would give you
more work in case you were in need of extending your application in regard to taking decision based on HTTP version and 200 code.
You would need to mess with handle_success to adjust it to your needs. 

When using handle arguments to create new combinations of events it spares you time when debugging applications also extending
them with new functionalities.

You can spawn events in SuperSocket instances anywhere in your application as long you keep reference to the instances. There will exist
situations it happens an event in a SuperSocket instance and it is necessary to spawn events in another SuperSocket instance.

Consider the example below.

~~~python
from untwisted.network import SuperSocket

CLOSE = 0
ERROR  = 1
def handle_close(peer, ssock):
    ssock.drive(ERROR)
    print('Peer closed')

def handle_error(ssock):
    print('Channel is closed. Peer closed.')

def create_chan(peer):
    ssock = SuperSocket()
    peer.add_map(CLOSE, handle_close, ssock)
    return ssock

peer = SuperSocket()
ssock = create_chan(peer)
ssock.add_map(ERROR, handle_error)
peer.drive(CLOSE)
~~~

Would output.

~~~
Channel is closed. Peer closed.
Peer closed
~~~

The above example simulates the scenary where a given connection depends on other connection to remain alive. Obviously it would be
possible to just keep a reference to the peer connection then close it when CLOSE event happens. 

The obvious manner wouldn't allow parts of your application to know what happened with the peer connection. When using ERROR in that 
scenary it could allow your application to be extended more easily when in is necessary. 

Imagine you had 100 connections depending on a single connection to remain alive and different actions to be taken
for each one of the connextions. it would justify the ERROR event being introduced.



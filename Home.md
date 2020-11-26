Welcome to the untwisted wiki!

In this wiki you'll find enough documentation to get along
with untwisted design. :)

The event-driven paradigm is a powerful tool to deal with some specific systems, in the event-driven paradigm
the flow of the program is based on events. Events are intrinsically related to handles, if there is a handle
mapped to an event and such an event occurs then the handle is called. An event can carry arguments that better
characterize the type of happening that is related to the event. 

In untwisted context, events can be any kind of python object, an integer, a function, a class, an exception etc.
It is possible to map one or more handles to a given event, when the event occurs then the handles will be called
with the event's arguments.

In event-driven applications there will exist generally an event loop that is responsible by processing a set of handles
according to some set of events. Untwisted reactor is responsible by processing a set of handles according to a few basic
events. These basic events are related to the state of a given set of sockets. So, when a socket is ready to send data
it spawns an event WRITE, when there is data available for reading then it spawns READ, etc.

Untwisted is built on top of the concepts of super sockets and extensions. A super socket is a socket that is also
an event emitter. The reactor scales opened super sockets for read and write events.

When a given handle that is mapped to a given event also spawns an event then it is said to be an extension
in the untwisted context.

~~~python

~~~

Untwisted has builtin extensions that are used to abstract the complexity of implementing client or server networking
applications.


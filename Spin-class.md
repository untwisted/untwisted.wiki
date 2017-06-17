The Spin class is a socket class that inherits from Dispatcher class. The untwisted reactor scales
which file descriptors are ready for reading or writting then notifies the Spin instances of such
events. The basic two events that can occur in the Spin class are READ and WRITE. Every other event
that can happen and is associated with a Spin instance is generated from these two ones.

When a Spin class is created and handles are mapped to events it is needed to call the method mainloop
of the reactor in order to get events being processed for the file descriptors.

~~~python
from untwisted.network import Spin, core

sock = Spin()

# Install events in sock.
# Connect the socket to a host.

core.gear.mainloop()
~~~

The method core.gear.mainloop is used to process the events, after such a method being called
the program will be listening for events that are related to the file descriptors.

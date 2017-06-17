Untwisted reactor is an event loop that listen for events that are related to file descriptors. When
objects that are associated with file descriptors are created in untwisted then they are registered
in the reactor for reading and writting events.

Untwisted implements the following reactors.

**Select**

The select reactor can be used in Unix and Win32 platforms.

**Epoll**

The epoll reactor is used in Linux platforms, it is default in Linux.

**Poll**

It is used in Unix platforms (Not implemented yet).

Untwisted Tasks are a mean to take action when a events happen with one or more SuperSocket instances.
Consider the scenary where you open 100 connections then you send data through these connections and receive data.
The data is processed then your application changes its state. 

When all the connections are down you just need to stop untwisted reactor and say good bye. That is
the situation where you would use a Task.

Consider the simple port scan below.

~~~python
from untwisted.network import SuperSocket
from untwisted.client import Client, CONNECT, CONNECT_ERR
from socket import socket, AF_INET, SOCK_STREAM
from untwisted.task import Task, DONE
from untwisted.core import die
from untwisted import core

def is_open(ssock, port):
    print('Port %s is open.' % port)

def create_connection(addr, port):
    ssock = SuperSocket()
    Client(ssock)
    ssock.add_map(CONNECT, is_open, port)
    ssock.connect_ex((addr, port))
    return ssock

def scan(addr, min, max):
    task = Task()
    for ind in range(min, max):
        task.add(create_connection(addr, ind), CONNECT, CONNECT_ERR)

    task.start()    
    task.add_map(DONE, lambda task: die())

if __name__ == '__main__':
    from optparse import OptionParser
    parser   = OptionParser()
    parser.add_option("-a", "--addr", dest="addr", metavar="string", default='localhost')
    parser.add_option("-x", "--max", dest="max", metavar="integer", default=480)
    parser.add_option("-n", "--min", dest="min", metavar="integer", default=70)

    (opt, args) = parser.parse_args()
    scan(opt.addr, int(opt.min), int(opt.max))
    core.gear.mainloop()
~~~

That example will open connections to a given host in a range of defined ports. When each one of the connections
fires either CONNECT or CONNECT_ERR it will just get the lambda below executed.

~~~python
lambda task: die()
~~~

Then the reactor stops. If there wasn't Task class it wouldn't be possible to take an action based
on what happens with SuperSockets. A Task instance is a mean to take decision on a set of events
from different SuperSocket instances.

The statement below tells the task to spawn DONE when all the SuperSocket instances have either CONNECT or CONNECT_ERR
spawned. The Task class inherits from Dispatcher that is also an event emitter. The Dispatcher class can be inherited to build
other specific event emitters like Task.

~~~python
        task.add(create_connection(addr, ind), CONNECT, CONNECT_ERR)
~~~
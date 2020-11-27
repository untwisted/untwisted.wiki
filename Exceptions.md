When handles are executed on events it may occur of exceptions being raised. When an exception is raised inside an event handle
it prints out the exception with the event arguments for debugging purposes.

Consider the example.

~~~python
from untwisted.network import SuperSocket

def handle(ssock):
    print('1/0:', 1/0)

ssock = SuperSocket()
ssock.add_map('Event', handle)
ssock.drive('Event')
~~~

Would output.

~~~
Traceback (most recent call last):
  File "/usr/local/lib/python3.9/site-packages/untwisted/dispatcher.py", line 68, in drive
    handle(self, *params)
  File "<stdin>", line 2, in handle
ZeroDivisionError: division by zero
Event:'Event'
Args:()
~~~
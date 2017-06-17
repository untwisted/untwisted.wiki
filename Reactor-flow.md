The ways to control the reactor flow, it is through raising exceptions.

### The Root exception

The Root exception is used to avoid other events/handles from being processed in the actual event chain after a given condition
is satisfied.

~~~
from untwisted.core import Root

def handle0(spin):
    raise Root

def handle1(spin):
    print 'It will not be printed'

xmap(spin, WRITE, handle0)
xmap(spin, WRITE, handle1)
~~~

### The Kill exception

The Kill exception is used to stop the reactor from processing remaining events.

~~~python
from untwisted.core import Kill

def handle(spin):
    raise Kill

core.gear.mainloop()
~~~

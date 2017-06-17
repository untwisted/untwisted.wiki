Untwisted reactor is implemented on top of a non blocking design that uses  select, poll 
functions to wait for I/O completion. The code that is being executed in the untwisted reactor thread can't
hang otherwise the reactor scales poorly. In situations where heavy computations need to be done it is
needed to use threads.

### Job class

The job class constructor takes a function that is executed inside a new thread.

### A basic example (sum.py)

The example below spawns some threads that perform simple calculations.

~~~python
from untwisted.network import core, xmap
from untwisted.job import Job, DONE
import time

def sum(x, y):
    time.sleep(3)
    return x + y

def show(job, result):
    print result

for ind in xrange(100):
    job = Job(sum, ind, 1000)
    xmap(job, DONE, show)

core.gear.mainloop()
~~~

The function sum is called with two arguments then processed in a new thread when it returns the show function
is called with the sum return value and the Job instance.

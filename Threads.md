It is also possible to spawn threads to perform actions that would hang the reactor consequently
lowering down performance. Untwisted provides the Job class that is an abstraction to spawn a thread
to execute some function.

~~~python
from untwisted.core import die
from untwisted import core
from untwisted.task import Task
from untwisted.job import Job, DONE
import time

def sum(x, y):
    time.sleep(3)
    return x + y

def show(job, result):
    print(result)

task = Task()
# Tell the task it can start trigging events.
task.start()

for ind in range(100):
    job = Job(sum, ind, 1000)
    job.add_map(DONE, show)
    task.add(job, DONE)

task.add_map(DONE, lambda task: die())
core.gear.mainloop()
~~~

The previous code spawns 100 jobs, it passes as parameter the sum function that makes
a call to time.sleep then returns the sum of the x and y values that were passed to each
one of the jobs. 

The Job class is also an event emitter when the function that was passed ends it spawns DONE
event and all the handles mapped to DONE will get the result value of the function that was executed
in the thread.

The example also makes usage of the Task class to keep track of when all jobs were executed to end up
with the reactor execution.
Timers are a mean of executing a given callback after a period of time once or regularly. Untwisted provides
two classes to perform those actions.

~~~python
from untwisted.timer import Timer
from untwisted import core

def callback():
    print('Executed!')

if __name__ == '__main__':
    timer = Timer(2, callback) 
    core.gear.mainloop()
~~~

The above example would execute callback once after two seconds.

When you need to have a given callback executed periodically then you use Sched.

~~~python
from untwisted.timer import Sched
from untwisted import core

def callback():
    print('Executed!')

if __name__ == '__main__':
    timer = Sched(2, callback) 
    core.gear.mainloop()
~~~


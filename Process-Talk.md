Untwisted also allows to spawn processes then read and write to them. There are two possible manners, the first one is using
a thread based approach, the second one is using the process file descriptor but would work only on Unix-like systems.

The unix-like fashion would be.

~~~python
from untwisted.network import Device
from untwisted.file_reader import FileReader, LOAD, CLOSE
from untwisted.file_writer import FileWriter, DUMPED
from subprocess import Popen, PIPE, STDOUT
from untwisted import core
from untwisted.core import Kill

def on_close(dev, err):
    print('On CLOSE ...', err)

    dev.destroy()
    dev.close()
    raise Kill

def on_load(dev, data):
    print('On LOAD ...', data)

child  = Popen(['python', '-i'], stdout=PIPE, stdin=PIPE, stderr=STDOUT)

stdout = Device(child.stdout)
stdin  = Device(child.stdin)

FileWriter(stdin)
FileReader(stdout)
stdin.dump(b'print("hello world!")\n')

stdin.add_map(DUMPED, lambda dev: stdin.dump(b'quit()\n'))
stdout.add_map(LOAD, on_load)
stdin.add_map(CLOSE, on_close)
stdout.add_map(CLOSE, on_close)

core.gear.mainloop()
~~~

It merely spawns a python process then dumps the code string below to it.

~~~python
print("Hello world!")
~~~

The interpreter process executes the code sent then outputs Hello world!. When it 
sends 'quit()' the interpreter process dies then CLOSE is spawned in the Device instance.

The Device instance is also an event emitter as in the fashion of SuperSocket. It abstracts
working with processes on Unix-like systems.

The lines below are wrapping the process stdout and stdin.

~~~python
stdout = Device(child.stdout)
stdin  = Device(child.stdin)
~~~

The Device constructor sets them to non blocking mode. The interesting thing to notice it is that
you could use all text based extensions in untwisted with processes as well. 

You could open an ssh process and use untwisted.splits.Terminator to tokenize messages coming from the ssh process.

The lines below install extensions to work with Device instances, they abstract complexity to work as it happens with
SockWriter, SockReader etc. These extensions spawn LOAD, DUMPED and CLOSE.

~~~python
FileWriter(stdin)
FileReader(stdout)
~~~

When on_close is called it raises Kill that is meant to stop the reactor as die function does.

The portable approach consists of using the classes ChildStdin, ChildStdout, ChildStderr. These classes are
used to read from stdout, stderr and write to stdin.

~~~python
from untwisted.expect import ChildStdout, ChildStderr, ChildStdin
from subprocess import Popen, PIPE
from untwisted.event import LOAD, CLOSE
from untwisted.core import die
from untwisted import core


def on_stdout(stdout, data):
    print('Stdout data: ', data)

def on_stderr(stderr, data):
    print('Stderr data:', data)

def on_close(expect):
    print('Closing..')
    die()

if __name__ == '__main__':
    code = b'print("hello world")\nprint(1/0)\nquit()\n'

    proc   = Popen(['python', '-i', '-u'], stdin=PIPE, stdout=PIPE, stderr=PIPE)
    stdin  = ChildStdin(proc)
    stdout = ChildStdout(proc)
    stderr = ChildStderr(proc)
    
    stdin.send(code)
    stdout.add_map(LOAD, on_stdout)
    stderr.add_map(LOAD, on_stderr)
    stdout.add_map(CLOSE, on_close)
    core.gear.mainloop()
~~~    

The above code sends lines of code to a Python interpreter instance and promotes the raising of an exception. When
the exception occurs the python interpreter writes the exception description to stderr then a LOAD event happens on
the ChildStderr instance.

When the python interpreter writes to stdout then ChildStdout instance has a LOAD event fired as well. The ChildStdin
is a wrapper aroudn the process to send data to the process itself.

Both ChildStdout, ChildStderr are event emitters, you can bind handles to it in the same fashion as you would do with SuperSocket or Device instances.
As it occurs with Supersocket or Device it is possible to reuse existing extensions like those in untwisted.splits once them are working on LOAD
event.

That would output.

~~~
Stderr data: b'Python 3.9.0 (default, Oct  6 2020, 00:00:00) \n'
Stderr data: b'[GCC 10.2.1 20200826 (Red Hat 10.2.1-3)] on linux\n'
Stderr data: b'Type "help", "copyright", "credits" or "license" for more information.\n'
Stdout data:  b'hello world\n'
Stderr data: b'>>> >>> Traceback (most recent call last):\n'
Stderr data: b'  File "<stdin>", line 1, in <module>\n'
Stderr data: b'ZeroDivisionError: division by zero\n'
Closing..
~~~


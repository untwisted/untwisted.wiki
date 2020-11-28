The Terminator extension is a tokenizer for messages. It spawns Terminator.FOUND event on each one of the chunks
of a given message based on a delimiter.

Many internet protocols are based on a delimiter to convey meaningful informaton, take as an example IRC protocol.

~~~python
from untwisted.network import SuperSocket
from untwisted.splits import Terminator
from untwisted.event import LOAD

def handle_found(ssock, line):
    print('Line:', line)

ssock = SuperSocket()
Terminator(ssock)

ssock.add_map(Terminator.FOUND, handle_found)
ssock.drive(LOAD, b'abc\r\ncde\r\n')
~~~

That would output.

~~~
Line: b'abc'
Line: b'cde'
~~~

The Terminator constructor accepts also a parameter delim that defines the token to be used
to split the messages.

The Terminator extension works on LOAD event thus it can be reused with Device, SockReaderSSL, 
SockReader, ChildStdout, ChildStderr emitters.
The AccUntil extension is an accumulator, it accumulates message data until a given delimiter arises When it arises it splits
the data into two chunks using the defined delimiter.

~~~~python
from untwisted.network import SuperSocket
from untwisted.splits import AccUntil
from untwisted.event import LOAD

def handle_done(ssock, chunk0, chunk1):
    print('Chunks:', chunk0, chunk1)

ssock = SuperSocket()
acc = AccUntil(ssock)
acc.start()

ssock.add_map(AccUntil.DONE, handle_done)
ssock.drive(LOAD, b'abc\r\n\r\ndef')
~~~

The default delimiter is '\r\n\r\n' you can change the delimiter when calling the AccUntil.start
method.

Like in.

~~~python
acc.start(';')
~~~

Such an extension also works on LOAD event.

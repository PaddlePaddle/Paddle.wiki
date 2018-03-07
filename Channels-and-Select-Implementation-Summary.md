This covers details of the recent work and implementation of two critical pieces of CSP: Channels, and the Select Operator.

# Channels redesign

The original design and implementation for Channels had the following shortcomings:
* They blocked when there were multiple senders and receivers for a channel. This is a requirement to be able to support `select`.
* Buffered and Unbuffered Channels were implemented separately, with the potential to cause inconsistency in implementations.

To solve these problems, we sought inspiration from the design of channels in Go (https://github.com/golang/go/blob/master/src/runtime/chan.go) and as summarized here: http://www.tapirgames.com/blog/golang-channel.

Key ideas that we got inspired from include:

* Use of separate send and receive queues to keep a track of channels waiting to receive or send to the queue, aside from a buffer queue that holds that data being passed.
* Direct send-receives between threads when there was nothing waiting in the buffer.
* Unified implementation for both buffered and unbuffered channels.
* Scenarios in which to panic and block.


# Select design and implementation


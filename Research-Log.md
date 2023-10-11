### October 11 2023

_this is just a really informal attempt on my end to work through the information necessary to complete this project, and to re-explain concepts from the resources mentioned in my own words._

Sockets are the endpoints in a bi-drectional communication channel, and allow communication between a server and 1+ client(s). We'll set up a socket on each client so they can interact with each other via the server.
- INET vs STREAM sockets (pick one) 
- Blocking vs non-blocking sockets (what is the difference?

Sockets are a form of IPC (Inter-Process Communication), and the most popular form of IPC by far. It's the first choice for cross-platform communication.
Connecting sockets are usually the ones "starting the conversation" when they send in a request-- and they use two verbs for communication, `send` and `recv`. Not sure what the purpose of `flush` is yet but I think it has to do with the buffer. 

Calls to `send` and `recv` operate on network buffers. When you hand them a byte they aren't always the thing handling them, and they don't always handle the ones you expect from them-- they focus on handling the network buffers. `send` and `recv` return when the network buffers have been filled or emptied (`send`/`recv`), and when they return they tell you how many bytes they handled-- then you have to call those commands until the message has been dealt with. When `recv` returns 0 bytes, it means the other side has closed/is closing the connection, so no more data will be received.
* sockets must either:
* be fixed length
* be delimited
* indicate how long they are
* end by shutting down the connection
I think these points are related to the previous about unbroken connections.


Important to note there is no EOT (End of Transmission) on sockets?
IF a socket `send` or `recv` returns after handling 0 bytes, the connection has been broken. BUT if the connection has not been broken, you might wait on a `recv` forever. (by what lack of mechanism doesn't break the connection, I am not sure)

We'll also use multithreading-- one thread per client, which will help support our "group chat" feature. This multithreading will allow each client to communicate with the server on their own.

We'll have two scripts-- one being run once for the server, and one client-side script that each client will run to connect to the server.


Sources:

[Example 1](https://www.geeksforgeeks.org/simple-chat-room-using-python/)

[Example 2](https://thepythoncode.com/article/make-a-chat-room-application-in-python)

[Socket Programming HOWTO](https://docs.python.org/3.10/howto/sockets.html)

**Questions**

> INET/IPv4 sockets or STREAM/TCP sockets?
> Difference between blocking and non-blocking socket?
> using `flush` between `send` and `recv`?
> What causes a connection to not be broken after a `send` or `recv` if it returns 0 bytes? If that's even the correct question to ask.

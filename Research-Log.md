### October 11 2023
Sockets are the endpoints in a bi-drectional communication channel, and allow communication between a server and 1+ client(s). We'll set up a socket on each client so they can interact with each other via the server. 

We'll also use multithreading-- one thread per client, which will help support our "group chat" feature. This multithreading will allow each client to communicate with the server on their own.

We'll have two scripts-- one being run once for the server, and one client-side script that each client will run to connect to the server.

[Example 1](https://www.geeksforgeeks.org/simple-chat-room-using-python/)

[Example 2](https://thepythoncode.com/article/make-a-chat-room-application-in-python)

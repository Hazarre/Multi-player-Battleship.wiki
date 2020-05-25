### Design
Gen0th zero game server simply passes on game moves information via a buffer between the two players (client1 and client2) with TCP.

### Implementation 
Follow the c implementation for TCP. For the server, use socket(), setsockopt() bind(), listen(), accept() defined in the Unix standards to connect with the clients. For clients, use socket() and connect(). Once connection is established, use send() and read() to pass buffer data between the client and server. Finally, close() sockets when done. 
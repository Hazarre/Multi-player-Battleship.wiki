### Design 
In order to host multiple game sessions at once, we need a multiprocess server program. The communication is defined in communication.txt. In this particular design, the server.py program is independent of game logic. This makes the testing of it simpler -- involving only 1) recv() message, 2) conversion of socket byte string into the format for the game functions in battleship.py to take properly, and 3) send() message every game update. 

### Implementation
This time we choose to implement the server in Python for its conciseness. We use similar socket APIs as in gen0th, but we call their Python wrapper. Once two clients are accepted, the server calls a Process() from the mulriprocess library to start a game session for the two clients. 

### Words on Teamwork 
It's important to specify the APIs and communication protocols before working on a group coding project-- what data types are passed along, what they mean, etc. This would enable different segments of the whole project to be developed independently. This is where an overall understanding of how sockets and how local intercommunication between program work is crucial. 

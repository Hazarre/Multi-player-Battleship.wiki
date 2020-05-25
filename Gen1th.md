### Design 
In order to host multiple game sessions at once, we need a multiprocess server program.

### Implementation
This time we choose to implement the server in Python for its conciseness. We use similar socket APIs as in gen0th, but we call their Python wrapper. Once two clients are accepted, the server calls a Process() from the mulriprocess library to start a game session for the two clients. 

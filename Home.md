# Server commands
## Client authentication
### User and password
Before any commands can be sent to the server the client has to authenticate with user and password.  
The user has to be unique and can exist only once.  
This has to be done with the `AUTH10` command followed by username and hashed password. 


The answer is a unique token generated out of user, password and random information.  
The token can be generated only once for a given user. If the same user tries to generate a token again with another `AUTH10` command this is rejected.

The server saves both username and hash in a user table along with the generated token.

[[https://github.com/FlauschBert/scored/blob/master/concept/server_commands.png]]
# Server commands
## Client authentication
### User and password
#### Initial authentication and token generation
Before any commands can be sent to the server the client has to authenticate with user and password.  
The user has to be unique and can exist only once.  
This has to be done with the `AUTH10` command followed by username and hashed password:  
`AUTH10|u8:<512 bit hash of password>|u8<length in bytes>|u8:<username>`.

The answer is a unique token generated out of user, password and random information:  
`TOKN10|u8:<512 bit hash of token>`.  
The token can be generated only once for a given user. If the same user tries to generate a token again with another password hash the command is rejected. If the user sends the same username and password hash combination the token once generated is returned again.

#### Changing the password
If the client wants to change the password of a user the command `RETH10` has to be used:  
`RETH10|u8:<512 bit hash of token>|u8:<512 bit hash of new password>`.

The answer is a new unique token generated as above.

#### Removal of user and all connected information
If the client wants to remove a user it has to send the `REMV10` command

The server saves both username and hash in a user table along with the generated token.

[[https://github.com/FlauschBert/scored/blob/master/concept/server_commands.png]]
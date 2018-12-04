# Server commands
## Client authentication
### User and password
Before any commands can be sent to the server the client has to authenticate with user and password.
The user has to be unique and can exist only once.

The answer is a unique token generated out of user, password and random information. The token can be generated only once for a given user.
[[https://github.com/FlauschBert/scored/blob/master/concept/server_commands.png]]
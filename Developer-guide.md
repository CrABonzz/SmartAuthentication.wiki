Here I'll present you some internals of the code.

## Security notes
### Hashing & Salt
* The passwords are hashed using SHA512.
* The hashing repeats large numbers of iterations.
* The passwords are also salted with random salt, different for every user.

### Blocking
On many failed login attempts, the user gets
* Notified by mail
* Blocked

### Check input
* The user password strength is checked
* The user's email validity is check (email regex). 

### Internal code
* The GUI is using PythonQT, which isn't very beautiful, but pretty simple to understand.
* The passwords file is a json file, instead of some random bits.

### Future development
The interface for adding another authentication method is pretty simple.
On thinking of new graphical password, one can add another checkbox.
Look at the issues page in order to help developing this pilot.

# Pilot
## This is only a pilot
Of course this is not a complete tool. What I wanted to achieve is pilot for graphical password feeling.
There are some pitfalls in this software, for example that the passwords file is stored on the user computer.
In a real tool the passwords will be stored on some server, and the user will interact with the server.
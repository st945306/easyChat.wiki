## API in _Client_ for _UserInterface_

* void createSocket()
  * brief: create socket and connect to server
  * para: none
  * return: none

* boolean login(String name, String password)
  1. brief: login to exist account
  2. para: user's name and password
  3. return: true if successfully logged in, false otherwise

* boolean register(String name, String password)
  1. brief: register a new account
  2. para: user's name and password
  3. return: true if successfully registered, false otherwise
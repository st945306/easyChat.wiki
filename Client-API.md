## API in _Client_ for _UserInterface_
#### **DO NOT** use method that is not in the list or you will GG <del>ininder</del>!

* void createSocket()
  * brief: create socket and connect to server
  * para: none
  * return: none

* boolean login(String name, String password)
  * brief: login to exist account
  * para: user's name and password
  * return: true if successfully logged in, false otherwise

* boolean register(String name, String password)
  * brief: register a new account
  * para: user's name and password
  * return: true if successfully registered, false otherwise

* int checkOnline(String targetName)
  * brief: check if a user is online
  * para: user's name you want to check
  * return: 1 if the user is online, 2 if the user is offline, 3 if the user does not exist

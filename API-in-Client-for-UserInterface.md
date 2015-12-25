#### **DO NOT** use method that is not listed or you will GG <del>ininder</del>!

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

* void createFileSocket()
  * brief: create file socket
  * para: none
  * return: none

* int checkOnline(String targetName)
  * brief: check if a user is online
  * para: name of the user you want to check
  * return: 1 if the user is online, 2 if the user is offline, 3 if the user does not exist

* boolean selectTarget(String targetName)
  * brief: select a target to chat with
  * para: name of the user you want to chat to
  * return: true if the user exist, false if the user does not exist

* void send(String message)
  * brief: send message to the selected target
  * para: message to send
  * return: none

* String receive()
  * brief: **non-blockingly** receive all new messages from target
  * para: none
  * return: messages or empty string if there's no new message









* void logout()
  * brief: logout
  * para: none
  * return: none


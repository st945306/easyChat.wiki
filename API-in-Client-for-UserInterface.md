#### **DO NOT** use method that is not listed or you will GG <del>ininder</del>!

* void createSocket()
  * brief: create socket and connect to server. must be called
  * para: none
  * return: none

* boolean login(String name, String password)
  * brief: login to exist account. one of login() or register() must be called
  * para: user's name and password
  * return: true if successfully logged in, false otherwise

* boolean register(String name, String password)
  * brief: register a new account. one of login() or register() must be called
  * para: user's name and password
  * return: true if successfully registered, false otherwise

* void createFileSocket()
  * brief: create file socket. must be called
  * para: none
  * return: none

* int checkOnline(String targetName)
  * brief: check if a user is online
  * para: name of the user you want to check
  * return: 1 if the user is online, 2 if the user is offline, 3 if the user does not exist

* boolean createChatRoom(String chatRoomName)
  * brief: create a chat room with chatRoomName
  * para: name of the chat room
  * return: true if chat room create successfully

* boolean selectTarget(String targetName)
  * brief: select a target to chat with. one of enterChatRoom() or selectTarget() must be called
  * para: name of the user you want to chat to
  * return: true if the user exist, false if the user does not exist

* boolean enterChatRoom(String chatRoomName)
  * brief: enter a chat room. one of enterChatRoom() or selectTarget() must be called
  * para: chat room name you want to enter
  * return: true if enter successfully

* String[] getChatRoomMember()
  * brief: get the name list of members in the chat room. must be called after enterChatRoom() is called
  * para: none
  * return: a String array as name list

* void send(String message)
  * brief: send message to the selected target
  * para: message to send
  * return: none

* String receive()
  * brief: **non-blockingly** receive all new messages from target
  * para: none
  * return: messages or empty string if there's no new message

* void sendFile(String fileName)
  * brief: send file to the selected target
  * para: file to send
  * return: none

* boolean receiveFile()
  * brief: **non-blockingly** receive the new file from target. write file to local directory automatically
  * para: none
  * return: true if a file is received. false otherwise

* void store(String his)
  * brief: store history. must be called after enterChatRoom() or selectTarget(), and before the next selectTarget() or logout()
  * para: a String as history
  * return: none

* String restore()
  * brief: restore history. must be called after enterChatRoom() or selectTarget()
  * para: none
  * return: a String as history. empty String if there's no history



* void logout()
  * brief: logout
  * para: none
  * return: none

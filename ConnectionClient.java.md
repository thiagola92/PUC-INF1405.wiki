```Java
public ConnectionClient(Socket socket)
```
Save the socket and creates the input and output from it.  
__socket__ - Socket that this connection will output and input from.

```Java
public ArrayList<String> getHistoric()
```
Historic is one static attribute that exist in every single ConnectionClient, so it doesn't matter from which connection you take.

```Java
public void sendMessage(String message)
```
Send the String to the client.  
__message__ - String that will send to the client.

```Java
public String[] receiveMessage()
```
Wait until the client say something, after receive the message it will separate into arguments.  
The part of the string that separtes arguments is on [Language](https://github.com/thiagola92/PUC-INF1405/wiki/lANGUAGE.java).  
Let's say that the separator is __|__.  
One message like `Hi Marry|Would go out with me?|Right now?|No?|:(`.  
It will be separate in 5 arguments:  
**[0] -** Hi Larry  
**[1] -** Would go out with me?  
**[2] -** Right now?  
**[3] -** No?  
**[4] -** :(  
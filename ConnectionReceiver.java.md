```Java
public ConnectionReceiver(int port, int howManyWait)
```
Wait N connections to be made throught the port X.  
__port__ - Port to listen.  
__howManyWait__ - Wait this number of players to connect.

```Java
public ArrayList<ConnectionClient> getConnections()
```
Get all coonections made when the class was created.
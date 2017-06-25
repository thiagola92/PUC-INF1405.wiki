```Java
public Manager(int port, int howManyWait)
```
Creates [ConnectionReceiver](https://github.com/thiagola92/PUC-INF1405/wiki/ConnectionReceiver.java), [Board](https://github.com/thiagola92/PUC-INF1405/wiki/Board.java) and [ServerFrame](https://github.com/thiagola92/PUC-INF1405/wiki/ServerFrame.java).  
__port__ - Port to listen.  
__howManyWait__ - Wait this number of players to connect, after this start the game.

```Java
public void run()
```
Loop that will get informations from [Board](https://github.com/thiagola92/PUC-INF1405/wiki/Board.java) and gives to [ServerFrame](https://github.com/thiagola92/PUC-INF1405/wiki/ServerFrame.java).
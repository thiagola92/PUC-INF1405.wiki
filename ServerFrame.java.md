```Java
public ServerFrame()
```
Create the window that show everything that is happen on the game.  
Inside it put the [BoardPanel](https://github.com/thiagola92/PUC-INF1405/wiki/BoardPanel.java), [PlayersPanel](https://github.com/thiagola92/PUC-INF1405/wiki/PlayersPanel.java) and [LogPanel](https://github.com/thiagola92/PUC-INF1405/wiki/LogPanel.java)

```Java
public void setPlayers(int size)
```
For the panel get the right size he needs to know how many players are playing.  
__size__ - Number of players playing.

```Java
public void updateBoardInfo(ArrayList<String> boardInfo)
```
Update the panel with the board information.  
__boardInfo__ - Information about the board.

```Java
public void updatePlayersInfo(ArrayList<String> playerInfo, int i)
```
Update the panel with the players information.  
__playerInfo__ - Information about this player.  
__i__ - Index of the player, number going from 0 to NUMBER OF PLAYERS.  

```Java
public void updateLogInfo(ArrayList<String> logInfo)
```
__logInfo__ - Information about the messages that the client send to the server.
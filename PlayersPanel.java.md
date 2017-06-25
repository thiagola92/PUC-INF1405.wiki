```Java
public PlayersPanel()
```
Creates a Panel with GridBagLayout inside PlayersPanel and one Array os JLabels that show the players information.

```Java
public void setPlayers(int quantity)
```
The number of players, so can create this number of labels and add to the GridBagLayout.  
__quantity__ - Number of players.

```Java
public void updatePlayersInfo(ArrayList<String> playerInfo, int index)
```
Update the JLabel from the __index__ with the new information.  
__playerInfo__ - The information about the player.  
__index__ - The index of the player information.
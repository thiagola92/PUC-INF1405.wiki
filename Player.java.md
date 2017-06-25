```Java
public Player(Board board, ConnectionClient connection)
```
Create the Player that interact with the Board and the client.  
__board__ - The Board which the Player will be interacting when needed.  
__connection__ - The client each the Player will listen and send message.

***
### get

```Java
public String getName()
```
Returns the name of the player.

```Java
public int getResets()
```
Returns the number of still left from this player.

```Java
public int getHealth()
```
Returns health from this player.

```Java
public Color getTeam()
```
Returns the player team, team is a Color.

```Java
public State getState()
```
Returns the state of the player.

```Java
public int getHandSize()
```
Returns the max cards this player can have.

```Java
public int getDamage()
```
Returns how much damage is gain from equipments.

```Java
public int getAttacks()
```
Returns how many attacks per turn is gain from equipments.

```Java
public int getDistance()
```
Returns how much distance is gain from equipments.

```Java
public int getDistance()
```
Returns how much range is gain from equipments.
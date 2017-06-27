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

```Java
public ArrayList<String> getPlayerInfo(Player player, boolean secret)
```
Compile all information about the Player into one ArrayList<String> and returns it.  
__player__ - Player that wants the information.  
This is usefull because each player see others different.  
__secret__ - If true, it will hide some information that others players shouldn't have.  

```Java
public ArrayList<String> getLogInfo()
```
Returns the historic log of everything that the server received.

***
### set

```Java
public void setResets(int resets)
```
Set the Player resets.  
If the resets hit 0 or less, it will end the game.  
__resets__ - Number of resets from the player.  

```Java
public void setHealth(int health)
```
Set the Player health.  
Health can't be less than 0.  
When health get to 0, it will decrease resets and set the state of the Player to State.DEAD.  
__health__ - New health from the player.  

```Java
public void setTeam(Color team)
```
Set the Player team, each team is a color.  
__team__ - Team color.  

```Java
public void setState(State state)
```
Set the State of the Player, States can limit what he can do.  
__state__ - New State of the Player.  

***
### card interactions

```Java
public void equipCard(Equipment equipment)
```
If the Player have the card in the hand, remove it and put on the Equipments.  
__equipment__ - The Equipment that will be add to the Player.  

```Java
public void receiveCards(Card[] card)
```
Add cards to the player hand.  
__card__ - Array of cards to be add to player hand.  

```Java
public void receiveCards(Card card)
```
Add one card to the player hand.  
__card__ - Card to be add to player hand.  

```Java
public void discardCard(Card card)
```
Search in the hand and equipments the card to be discard.  
Notice that it doesn't use the name to find the card, use card itself.  
__card__ - Card to be discarded.  

```Java
public void useCard(String cardName)
```
Search the Player hand for the card with the name X and use it.  
Notice that this method doeosn't discard the card, because some cards can be equipments and they doesn't go to the discard.  
__cardName__ - Name of the card to be search.  

```Java
private void limitCards()
```
While the card one the Player hand is bigger than X, it will stay in this loop asking for the player to discard a card.  

***
### player interactions

```Java
public void attackPlayer(Weapon weapon)
```
Attack another Player using one Weapon.  
Check if you can still attack this turn, if you can't the method ends.  
Make a list of Players alive, so you can't attack dead Players.  
Remove from this list every player that you don't have range to attack.  
Search the Player that you chosed and call, call `blockPlayer()` method from the target.  
Discard the Weapon.  
Increase resets if the target is dead after this attack.  
__weapon__ - Weapon used in the attack.  

```Java
public void blockPlayer(Player player, Weapon weapon)
```
Tell the Player that he is being attacked, tell who is attacking and how much damage will do.  
Ask if want to use some card to block.  
After the Player answer, check if this card is one from the cards that can block and is on the Player hand.  
Discard the card.  
__player__ - The Player that is attacking, so you can get information about who and damage bonus.  
__weapon__ - The Weapon used in the attack, so you can know the damage from the weapon.  

***
### techincal

```Java
public void updatePlayer(ArrayList<String> publicInfo)
```
Update the informations that the Player have about the game.  
Convert the information from one Array to one String and send to the Client.  
__publicInfo__ - All information that the Client needs to know.  

```Java
public void command()
```
Wait for the Client to send one command.  
Translate the command for one action.  

```Java
public void sendMessage(String message)
```
Send one message to the Client.  
__message__ - Message pass to Client.
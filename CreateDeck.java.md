```Java
public CreateDeck(ArrayList<Card> deck)
```
Call all methods that help create Cards and put on Deck.  
__deck__ - Deck that will receive the Cards.  

```Java
private void equipment(int quantity, String name, int damage,
        int attacks, int distance, int range, FunctionEquipment function)
```
Create an Equipment and put it on Deck.  
Repeat this X times.  
__quantity__ - How many cards equal this it will put on deck.  
__name__ - Name of the card.  
__damage__ - How much increase the damage from the Player's Weapon.  
__attacks__ - How many attacks more the Player can give in one turn.  
__distance__ - How much will increase the distance from others Players Weapons.  
__range__ - How much will increase the range from yours Weapons.  
__function__ - What the card will do when used.  

```Java
private void weapon(int quantity, String name, int damage,
        int range, FunctionWeapon function)
```
Create a Weapon and put it on Deck.  
Repeat this X times.  
Cards are handled as an abstract class.
Every type of card inherits the abstract class Card.

Card consists of:
- String cardName which represents the specific cards name
- constructor Card() which assigns the card its name
- abstract method activateCard() which models the logic of each card that inherits this class
- abstract method isDamageCard which determines with a boolean, whether a card is a damage card
- method getCardName which returns cardName

Card types:

# Programming Cards
Programming cards directly inherit from the abstract class Card.
Each specific programming card is assigned with its name on declaration, a specific card logic within the method activateCard() and isDamageCard() -> false as programming cards are not categorised as such.

The game consists of the following programming cards:

## Again
Repeat the programming in your previous register. If your previous register was a damage card, draw a card from the top of your deck, and play that card this register. If you used an upgrade in your previous register that allowed you to play multiple programming cards, reexecute the second card. This card cannot be played in the first register.
## MoveI
Move your robot in the direction it is facing by 1 space.
## MoveII
Move your robot in the direction it is facing by 2 spaces.
## MoveIII
Move your robot in the direction it is facing by 3 spaces.
## TurnRight
Turn your robot 90 degrees to the right. The robot remains in its current space.
## TurnLeft
Turn your robot 90 degrees to the left. The robot remains in its current space.
## PowerUp
Take one energy cube, and place it on your player mat.
## BackUp
Move your robot one space back. The robot does not change the direction it is facing.

# Damage Cards
Damage cards directly inherit from the abstract class Card.
Each specific damage card is assigned with its name on declaration, a specific card logic within the method activateCard() and isDamageCard() -> true.

The game consists of the following damage cards:

## Spam
This is the simplest form of damage. Robots must take a SPAM damage card when they are shot by a board  or robot laser.
## Trojan
When you program a Trojan horse damage card, you must immediately take two SPAM damage cards.
## Worm
When you program a worm damage card, you must immediately reboot your robot.
## Virus
When you program a virus damage card, any robot on the board within a six-space radius of you must immediately take a virus card from the draw pile.

Author @knis
## Tenets
In strict order.

1. The game aims to ease chemistry learning. As such, all chemistry definitions, concepts and phenomena referenced in the game _must_ be accurate, and all gameplay mechanics based on chemistry _must_ be accurate (must in the [RFC2219 sense](https://datatracker.ietf.org/doc/html/rfc2119))
1. The game _should_ be fun. The assumption is the more you play the likelier you'll learn chemistry, just by repetition
1. The game dynamics _should_ prevent a dynamic where a single player tells everyone else what to do (this is not fun)
1. The game _should not_ allow a single person to dominate the gameplay (unless it's fun for everyone)

## Base definitions
1. Name of the game is pending. "Chemistry-game" will be used temporarily.
2. Chemistry-game is a multiplayer, adversarial game. (instead of cooperative)
3. The game is based on rounds, where after each round there is a single winner.

## Gameplay elements
1. The game is played with cards.
2. Each player owns a personal set of cards.
3. A set of cards owned by a player is called a deck.
4. A deck is considered 'valid' when it complies with all deck-building rules. See Deck building for details.
5. Each card represents a single chemical element.
6. A chemical element is comprised of several properties. All of these properties are described in the element's game card. See Properties for details.
7. Each property has a comparison criteria, used to determine how a value wins against another for that property. See Properties.
8. Each player has a dedicated zone to discard their played cards, called the discard pile.

## Gameplay of a single round
1. A single player is chosen as the round leader.
2. The round leader picks a single chemical element property.
3. Each player secretly picks a single card from their respective deck.
4. Once all players picked, all cards are revealed.
5. The winner of the round is the player who chose the card with the best value of the chosen property, according to that property's comparison criteria.
6. After the winner has been decided, all players discard their played cards.
7. The round ends. 

## Deck building

1. A deck is a set of chemical element cards.
2. A valid deck complies with the following:
    1. It has no more than 3 copies of a single chemical element card.
    2. Has no more than 30 cards.

## Properties

| Property      | Description                                                     | Comparison criteria                   |
|---------------|:---------------------------------------------------------------:|--------------------------------------:|
| Name          | English common name for the element.                            | Lexicographically smaller value wins. |
| Atomic number | Number of protons the element holds.                            | Higher value wins.                    |
| Symbol        | Short representation of the element, one to three letters long. | Lexicographically smaller value wins. |

4. Atomic mass 
5. Electronegativity value
6. Valence number
7. Density value
8. Melting point
9. Boiling point




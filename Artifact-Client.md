Client acts as the main hub for interacting with Artifact's RESTful API and contains helper functions to extract data from it. Check the functions below for more information

---

## Functions

#### GetDeckSet(string cardSetId)
_returns CardSet_

Returns all cards from a card set. Only supports "00" or "01" right now

#### EncodeDeck(?)
_returns string_

Test text

#### DecodeDeck(string encodedDeckString)
_returns DecodedDeck_

Will decode a base64 encoded string and return a DecodedDeck object containing the deck name, all heroes (their card id & turn) and all cards (their card id & the card amount)
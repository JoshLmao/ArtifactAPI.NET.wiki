The Deck Viewer shows how you can decode an Artifact deck and extract all the relevant information for all the cards

![](https://github.com/JoshLmao/ArtifactAPI.NET/blob/master/repo_assets/exampleProject_preview.png)

### How it works

To start, all is needed is a deck code. If you don't have one, check below for an example one. Then, the code does the following:-

- Calls the method "**DecodeDeck(*string* deckCode)**" from the ArtifactClient class to get the **DecodedDeck** object
- Retrieved all relevant deck cards using the "**GetCardsFromDecodedDeck(*DecodedDeck* deck)**" method
- Fills in the heroes UI with their order
- Sorts all other cards by ManaCost
- Gets card totals for cards & items
- Finally, gets stats information about the deck, like the amount of a type of card

### Example Deck

Here is an example deck from Valve if you wish to try out the example

> "ADCJQUQI30zuwEYg2ABeF1Bu94BmWIBTEkLtAKlAZakAYmHh0JsdWUvUmVkIEV4YW1wbGU_"
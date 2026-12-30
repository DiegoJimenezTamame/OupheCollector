<div align="center">

<img src="images/logo.png" alt="Ouphe Collector logo" width="130" />

# Ouphe Collector, the web page

**Join a Magic tournament from any phone. No app and no account.**

### [Open the page](https://diegojimeneztamame.github.io/OupheCollector/play/)

<br />

<img src="images/tour-signup.webp" alt="The code of a tournament" width="24%" />
<img src="images/tour-round.webp" alt="A round with its clock and tables" width="24%" />
<img src="images/tour-cards.webp" alt="All cards of the set of a draft" width="24%" />
<img src="images/tour-podium.webp" alt="The podium" width="24%" />

</div>

---

Ouphe Collector is an Android app for Magic: The Gathering players. When somebody hosts a tournament with it, the players scan a QR code. Whoever doesn't have the app gets this page.

## For players

1. Scan the code with your camera, or open the page and type the six letters.
2. Write your name.
3. Leave the page open. Your table, your opponent and the clock appear by themselves.

You can also report your result, call the organizer, hand in a decklist, look through the cube or the set of a draft, and follow pairings and standings.

## For organizers

The page can host tournaments and leagues too, for example from an iPhone or a computer. Open it, then **Host** in the menu.

**On a TV:** open `diegojimeneztamame.github.io/OupheCollector/tv` and type the code. It shows the clock, the pairings and the standings in big.

## Privacy

- The server keeps what people write for a tournament: names, decks, lists and results. It goes when the organizer deletes the tournament, or after 120 days without changes.
- Only the player and the organizer can read a decklist.
- An account is optional.

## What is in this repository

Only what is online. The app and the source of these pages are developed in a private repository.

| Branch | What it holds |
|---|---|
| `master` | This text |
| `gh-pages` | The finished pages: tournaments (`play`), the TV (`tv`), the invitation to the app, and shared decks (`deck.html`) |

## Credits

Made by **[Diego Jimenez Tamame](https://github.com/DiegoJimenezTamame)**. Card data and pictures: [Scryfall](https://scryfall.com). Postcodes: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Shops and events: Wizards' Store & Event Locator.

<sub>Ouphe Collector is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.</sub>

`data/` holds packed card prices, combos and news for the app. A workflow copies them there four times a day.

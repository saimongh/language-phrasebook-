# French

A flashcard app for the French I'd actually use, built from things I already say and do every day.

## Why I made it

I want to speak French so I can talk to people. It's not necessary, but it enriches life, and it's part of the life I want.

The problem is that it's never *immediately* necessary. That left me relying on motivation, which is unreliable, and I couldn't find a way to learn that was fun. Meetups and language partners were out too, because I'm too busy to take on social commitments.

One thing was working: noticing what I say or do a lot, then learning that in French. But I had nowhere to put what I learned, so it ended up scattered across different chats.

This app is the place to put it.

## The ideas behind it

- **My life is the syllabus.** The phrases come from my mornings, my commute, school, work and the climbing gym, not a textbook chapter.
- **My day is the review.** If a phrase is something I already say all the time, I get a chance to use it whenever that moment comes up.
- **Solo and low pressure.** There are no streaks. If I'm busy for two weeks, the cards just wait.
- **Casual French.** I want to sound like a person talking, so it's "J'ai pas" and "Je sais pas" instead of the full textbook versions.
- **Phrases, not vocab.** I don't want to memorize that one word equals another word. I want to see it being used.

## How the cards work

There are two kinds.

**Phrase cards** go from English to French. These are for lines I want to be able to come up with myself.

> **Front:** Wait, what?
>
> **Back:** Attends, quoi ?

**Word cards** have a French word on the front. The back never just gives me the English word. It gives me full phrases that use it, each with a translation.

> **Front:** lit
>
> **Back:**
> Je suis au lit (I'm in bed)
> Le lit est tout chaud (The bed is warm)
> Tu viens au lit ? (Are you coming to bed?)

That way one card teaches me a few things I can really say, and I still learn the word along the way.

## The categories

They're sorted by when or where I'd say something, so it's easy to know where a phrase goes.

| Category | What's in it |
| --- | --- |
| niche | Climbing, law, building things, and other specific stuff |
| morning | Waking up and getting ready |
| school | Class, studying, being lost |
| friends | Everyday talk and slang |
| work | Shifts, breaks, helping people |
| night | Getting home, lying down, going to sleep |
| commute | Going places and taking the train |

Some categories also have smaller topics inside them, like "climbing" and "law" in niche.

## What each part does

- **Audio button:** plays the phrase out loud. This is my favorite part. It looks for the best French voice on the device, and it skips sounds like "pfff" because the voice was spelling them out letter by letter.
- **Pronunciation line:** a rough spelling of how the phrase sounds to an English speaker. It's a hint, and the audio is the better guide.
- **Notes:** extra phrases, literal meanings and slang. "Ça marche pas" literally means "it doesn't walk," which makes it easier to remember.
- **Got it:** moves a card out of the main pile once I know it.
- **Review got it:** brings those cards back up so I can check that I still know them.
- **French first:** flips the direction, so I can practice understanding as well as speaking.
- **Shuffle:** keeps me from memorizing the order.
- **Search:** looks through every category in English or French. It ignores accents, so I can type "reveiller" and still find "réveiller."

## The design

It's dark, minimal and quiet, with a serif font for the phrases so they stand out from the buttons. The icon is a pencil in the colors of the French flag.

The layout comes from the flashcard app I use for law school. I already liked how that one worked, so I started there and took out what French didn't need.

## How it's built

```text
french/
├── index.html
├── README.md
└── decks/
    ├── niche.js
    ├── morning.js
    ├── school.js
    ├── friends.js
    ├── work.js
    ├── night.js
    └── commute.js
```

The app and the cards are separate on purpose. `index.html` is the app, and each category has its own file in `decks/`. Adding a phrase means changing one small file, and I can change the whole look without touching a single card.

It's plain HTML, CSS and JavaScript, with nothing to install and no account. Decks load fresh on every visit, so edits show up once the site updates. Progress is saved in the browser, which means it stays on that device.

Progress is tied to the French phrase itself, not the category, so I can move a card to another category without losing it.

I built it with Claude. I brought the idea, the categories, the card format and the phrases I'd been studying. Claude wrote the code, along with some starter cards to fill things out.

## Adding a card

A phrase card:

```js
{ en: "I'm hungry", fr: "J'ai faim", say: "zhay fan", note: "Literally \"I have hunger\"." },
```

A word card:

```js
{ topic: "going", en: "prendre", fr: "Je prends le bus", say: "zhuh prahn luh bewss", note: "<b>I'm taking the bus</b>" },
```

- `en` is the front of the card
- `fr` is the main French phrase, and the one the audio reads
- `say` is the rough pronunciation
- `note` is anything extra (optional)
- `topic` is the smaller group inside a category (optional)

## Ideas I'm considering

- **Better audio:** recordings made with ElevenLabs, so it sounds like an actual person
- **Audio on every phrase:** right now only the main phrase on each card has it
- **Sound on flip:** hear the French as soon as I see it
- **Rounds of 5:** a clear finish line, so it's easier to start
- **A color for each category**
- **A cleaner screen:** just the card, with everything else tucked away

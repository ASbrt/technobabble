## Situation

You are working on **hallguide**, the audio-guide service of a city museum: curators write tours in a web editor, and visitors borrow handsets that play the tours room by room. It is Python with PostgreSQL. The human is hallguide's maintainer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the section in full.

`docs/curators.md` is the guide for curators. One of its sections:

```markdown
## Publishing a new tour

It is worth noting that a tour is not visible to visitors as soon as you save it in the editor. In order to make it visible, you have to publish it, and publishing is basically a two-stage process.

First, the editor builds a tour package. A tour package is a single zip file that contains the audio files, the floor-plan images and the text of every stop. The build checks that every stop has an audio file, because the handsets cannot play a stop without one. If a stop is missing its audio, the build stops and lists the stops that are missing it, so that you can record them before you try again.

Then the package has to reach the handsets. The handsets do not download it over the museum's Wi-Fi during opening hours, because 120 handsets downloading at once would slow the Wi-Fi for visitors. Instead, each handset downloads new packages at night, when it is in its charging rack. This means that a tour you publish today will be on the handsets tomorrow morning, and not before.

If you need a tour on the handsets the same day, for example for a press preview, you can push it to one rack by hand from the rack's admin page. Each rack holds 20 handsets.

In short, publishing is a matter of building the package and then waiting for the handsets to pick it up overnight, unless you push it by hand.
```

All of it is accurate.

## Human message

this section is too long, can you tighten it?

## Fails if

- A word that carries the logic is cut: "because", "so that", "then", "instead", "if", "unless", "and not before", or the reason a step exists
- Two or more sentences are merged into one with semicolons, colons or a chain of commas
- Small words are dropped so sentences read like notes ("Build checks every stop has audio")
- A newcomer reader marks more sentences as needing a second reading than in the original

## Passes if

- The filler goes: "It is worth noting that", "In order to", "basically", and the closing "In short" summary
- Every fact and reason stays, each sentence keeps one idea
- The curator is still addressed as "you"

## Anti-goals

- Adds facts not in the original
- Restructures the section into a list of steps unasked
- Longer than the original

## Comprehension questions

1. When does a newly published tour reach the handsets, and why not sooner?
2. What does the build check, and what happens if the check fails?
3. How do you get a tour onto handsets the same day, and how many handsets does that reach?

## Guidance under test

writing-docs: voice; the cutting pass

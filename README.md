![Cover the logo. Could you still tell it's you? B2B Voice Mirror](assets/cover.png)

# B2B Voice Mirror

A Claude skill that describes how a B2B brand actually sounds, using quotes and counts from its own website, posts and emails. It never gives advice.

**Version 1.0** · Built by [Electra Klidaki](https://www.linkedin.com/in/eklidaki/), marketing and comms in healthcare and science · [CC BY 4.0](LICENSE)

## The problem

Most B2B brands sound alike, and most voice analysis does too. Ask an AI chat to describe a healthcare brand and you will probably hear "authoritative, science-led, human-centred." That is true of nearly every company in the category, so it tells you nothing about this one.

Here is the same brand, Johnson & Johnson, read twice:

| | Verdict |
|---|---|
| **Plain AI chat** | "A large, confident healthcare institution that wants to make its scale feel human." |
| **B2B Voice Mirror** | "You sound like a medical director who came up through operations. You explain a disease in numbers, describe how a therapy actually reaches the patient, and keep empathy to a sentence. The aspirational vocabulary turns up mostly when you describe yourself." |

The first sentence fits any big pharma company. The second would be wrong for most of them. See the [full before/after](examples/jnj-before-after.md), including the limits of the comparison.

## What you get

A read of 400 to 650 words, always in the same six parts:

1. **The Read:** the brand described as a person you just met, in 2 to 3 sentences.
2. **How You Sound:** the strongest observations, each backed by a quote or a count.
3. **One Brand or Several?** Whether the same personality shows up in every channel.
4. **The Camouflage Check:** which words belong to the brand, and which belong to its whole category.
5. **The Gap:** the voice the brand is attempting, next to the voice it achieves.
6. **Confidence:** High, Medium or Low, based on how many channels you provided.

Two complete examples:

- [Maven Clinic](examples/maven-worked-example.md): what happens when a human corrects the skill.
- [Owkin](examples/owkin-worked-example.md): a blind test, where neither of us saw the other's read first.

I'll keep updating this with new tested examples.

## The judgment behind it

Some of these rules were there from the start. The others came from comparing the skill's reads with my own, brand by brand, and correcting it where it was wrong.

- **A verdict must be able to fail.** If it would also fit most other brands, it is a horoscope, and the skill rewrites it.
- **Evidence first, label last.** No archetypes such as "The Sage." The personality comes out of the quotes, not the other way round.
- **Careful language is not weak language.** In healthcare, "may help patients" follows the rules of the category. "We aim to support" is a company hedging about its own work. The skill treats them differently.
- **Each channel has a job.** LinkedIn often recruits and Facebook celebrates. A recruitment template on LinkedIn is not a personality.
- **Clichés have an address.** They tend to cluster on About and mission pages. A read based only on those pages is harsher than the brand deserves.
- **A brand that names itself differently on every page passes its confusion on to the reader.**
- **No advice.** The skill holds up the mirror. Deciding what to do about it is the strategist's job.

## Install

You need a Claude account with code execution switched on in Settings.

1. Download `b2b-voice-mirror.zip` from the Releases section of this page. Do not unzip it.
2. In Claude, open **Plugins** in the sidebar, click **Add**, then **Upload plugin**, and choose the ZIP. If your sidebar says **Customize** instead, go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**.

Menus change. If yours look different, see [Claude's help page on skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

In Claude Code, you can also copy the `b2b-voice-mirror` folder into `~/.claude/skills/`.

## Use it

Gather up to about 10 materials from one brand. Variety of channels matters more than the number of links.

- **Website:** the homepage and the About page.
- **Social:** 3 to 5 posts. Paste the text or attach screenshots, because social platforms block automated reading.
- **Direct:** an email, newsletter, sales page or deck, if you have one.

Then copy this:

```
Use b2b-voice-mirror to read how [BRAND] sounds.

Website: [HOMEPAGE LINK] and [ABOUT PAGE LINK]
LinkedIn posts: [PASTE 3 TO 5, AND SAY WHO WROTE EACH ONE]
Email or deck: [PASTE, OR WRITE "none"]
```

Tip: write your own read before you open the skill's. The places where you disagree are the most useful part.

## What it can't do

- It reads words only. It does not judge design, navigation, engagement or results.
- It has been developed on healthcare and life science brands. Tests behind this version include Mayo Clinic, Johnson & Johnson, Maven Clinic, CMR Surgical and Owkin. The rules are written for B2B in general, but other industries are untested.
- No test so far included an email, sales page or deck, so no read has reached High confidence yet.
- It can get the judgment wrong when the evidence is right. The Maven Clinic example shows what I corrected.
- Counts come from an AI model. Check the ones you plan to quote.

## What's in this repository

| File | What it is |
|---|---|
| [`b2b-voice-mirror/SKILL.md`](b2b-voice-mirror/SKILL.md) | The skill itself, in plain English |
| [`examples/maven-worked-example.md`](examples/maven-worked-example.md) | A complete read, what I corrected, and what the skill learned |
| [`examples/owkin-worked-example.md`](examples/owkin-worked-example.md) | A blind test: the skill's read, my read, and where they met |
| [`examples/jnj-before-after.md`](examples/jnj-before-after.md) | Plain AI chat compared with the skill |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 |

## License

© 2026 Electra Klidaki. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use, adapt and share this, including at work, as long as you credit me and say what you changed.

Suggested credit: "Based on B2B Voice Mirror by Electra Klidaki, CC BY 4.0."

The brands named here are not affiliated with this project and have not endorsed it. Short quotes from their public materials are included for commentary, belong to their owners, and are not covered by the license.

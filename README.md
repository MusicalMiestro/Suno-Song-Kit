# Suno Song Kit (PLUGIN FOR CLAUDE AI)

A Claude plugin that helps you write a song and get it ready for Suno v6.1.

Version 0.63 (beta). Created by Christopher Rowe, zombieradish@gmail.com

![The Write tab, with the lyric sheet next to the rhyme finder](docs/write.png)

Write your lyrics on one side and use the tools on the other. The kit helps you build the sound, checks for things that trip Suno up, and gives you a copy button for each box on Suno's page.

## Install

**In the Claude app:** [download the Suno Song Kit](https://github.com/MusicalMiestro/Suno-Song-Kit/releases/latest/download/suno-song-kit.plugin), open the file in Claude and press **Install**. The link always gets the newest version.

**In Claude Code:** run these two lines.

```
/plugin marketplace add MusicalMiestro/Suno-Song-Kit
/plugin install suno-song-kit@suno-song-kit-marketplace
```

Then type **/sunotoolkit** in any chat. The first time, Claude makes your own private copy of the kit and opens it. After that, the same command brings you back to your songs.

Claude may ask for permission the first time you save a song or use a Claude button. Say yes, or those parts won't work.

## Make your first song

1. Open **Songs** and press **New song**. Fill in the artist, album and title.
2. Open **Write** and put your lyrics on the lyric sheet. Mark each part with a name in square brackets, like `[Verse 1]`.
3. Open **Sound**. Type a genre and pick a feeling.
4. Build your band, then pick your production and mix.
5. Press **Write my style**. If you like it, press **Use this style**.
6. Open **Check** and fix the notes you agree with.
7. Open **Suno** and copy each box into the same box in Suno. Set the settings there by hand.
8. Listen to it, then write a run note about what you heard. Claude reads your last three notes when you ask for help.

There's also a sample song called "Porch Light" that you can look through.

## What's in it

| Tab | What it does |
|---|---|
| Songs | Keeps your songs by artist and album, with a profile for each artist |
| Write | Your lyric sheet, with the writing tools next to it |
| Structure | Song length for your BPM, an energy map and section tags |
| Sound | Builds your band, mix, style box and Exclude box |
| Check | Counts syllables and finds worn-out phrases, plus tags that fight your style |
| Suno | Settings, copy buttons, run notes and saved versions |
| Troubleshooting | Helps when a song comes out wrong |
| Help | Steps for every part, with a search box |

These are the tools on the **Write** tab:

| Tool | What it does |
|---|---|
| Chat | Claude can see your song and answer questions about it |
| Build backwards | Write the last line first, then the lines that lead up to it |
| Suggestor | New ideas for the whole song, one section or a few lines, with changes in red |
| Ideas | Things to try when you don't know what to write |
| Rhymes | Perfect and near rhymes, plus any slang you add |

On **Sound**, you pick the only instruments you want. The kit turns them into plain sentences for your style box.

![The Sound tab with a four-piece country band](docs/band.png)

When you're done, everything you need for Suno is on one page.

![The Suno tab with settings and copy buttons for lyrics, style and Exclude](docs/suno.png)

## Things you can ask Claude

These work in any chat, even without the kit open:

- "Write me a Suno style box for a slow country song with pedal steel."
- "Suno keeps adding a sax. How do I stop it?"
- "Add tags to these lyrics, but don't change my words."
- "Build my rhyme dictionary for the Suno Song Kit."

## Good to know

- **Your songs are private.** They save to your own Claude account. Nobody else can see them unless you share your page.
- **Some buttons use your Claude usage.** That's both chats, the Suggestor, Build backwards, Ideas, Write my style, the Style tweaker and Swap it in with Claude. The rest don't.
- **It doesn't make audio.** You copy the text over, and Suno makes the song.
- **Suno still guesses.** Good tags and styles help your odds, but they don't force anything.
- **Not using Suno?** Try the [Songwriter Tool Kit](https://github.com/MusicalMiestro/songwriter-toolkit). It's for beginners and has chords and a page you can print. You can have both installed.

## If something goes wrong

| Problem | Try this |
|---|---|
| Suno adds an instrument you didn't want | Put it in the Exclude box, and make sure your style and tags don't mention it. |
| Suno sings your directions | Put them in [square brackets], not (parentheses). |
| The vocal is too fast | Look for red syllable notes on the Check tab and shorten those lines. |
| A Claude button doesn't work | Open the kit inside Claude, not from a downloaded file. If it still fails, reload the page and say yes when it asks for permission. |
| There aren't many rhymes | You're on the 5,000-word starter list. Ask Claude to "build my rhyme dictionary for the Suno Song Kit" to get 50,000. |
| You lost some words | Look under **Versions** on the Suno tab. |

There's a lot more in the [full guide](plugins/suno-song-kit/HELP.md). Found a bug? [Open an issue](https://github.com/MusicalMiestro/Suno-Song-Kit/issues) and say what you clicked and what happened.

## Updating

In the Claude app, download the file again and install it. In Claude Code, run `claude plugin update suno-song-kit@suno-song-kit-marketplace` in your terminal. Then start a new chat and type **/sunotoolkit**. Claude will offer to update your copy. Your songs stay where they are.

Don't delete your copy of the kit to update it. Your songs are stored with it. See the [changelog](plugins/suno-song-kit/CHANGELOG.md) for what's different in each version.

Claude won't tell you when there's a new version. To hear about them, press **Watch** at the top of this page, then **Custom**, then **Releases**.

## Credits and license

Rhymes come from the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict), and the word order comes from [wordfreq](https://github.com/rspeer/wordfreq).

Free to use, change and share under the [GNU AGPL-3.0 license](LICENSE). If you share it or run a changed version for other people, you have to share your code under the same license.

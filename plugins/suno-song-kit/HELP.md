# Suno Song Kit (For 6.1): Help

Version 0.52 (beta)
Created by Christopher Rowe, zombieradish@gmail.com

This guide covers everything in the kit: how to install it, what every tab does, a full walkthrough from idea to Suno, and what to do when something goes wrong.

---

## Contents

1. What the kit is
2. Installing and opening it
3. The first time you open it
4. The top bar
5. The tabs, one by one
   - Songs
   - Write (with Chat, Build backwards, Suggestor, Ideas and Rhymes)
   - Structure
   - Sound
   - Check
   - Suno
6. A full walkthrough: idea to Suno
7. Suno rules the kit follows
8. The other commands in the plugin
9. Saving, devices and privacy
10. Updating the kit
11. Troubleshooting
12. Version history

---

## 1. What the kit is

The Suno Song Kit is a songwriting workbench for Suno v6.1 (models v6.1, v6.1-wild and v6-mini; 6 Pro and 6 Wild, the older v6 models, are in the menu too). It lives in your own Claude account as a private page, so only you can see it.

It does three jobs:
- **Write:** a notepad for lyrics and ideas, with a Claude chat beside it that can see your song.
- **Build:** the style box, Exclude list, section tags and Suno settings, in the formats Suno v6.1 reads best.
- **Check:** catches the things that make Suno go weird, plus lines that sound forced, cliched or AI-written.

When everything's ready, the Suno tab has a copy button for each box on Suno's page.

---

## 2. Installing and opening it

1. Install the plugin in Claude. Either open the `.plugin` file and press the install button, or in Claude Code run:
   ```
   /plugin marketplace add MusicalMiestro/Suno-Song-Kit
   /plugin install suno-song-kit@suno-song-kit-marketplace
   ```
2. In any chat, type **/sunotoolkit**. Depending on your app it may show up as **/suno-song-kit:sunotoolkit**. Either one works.
3. The first time, Claude makes your own copy of the kit and opens it. This takes a minute.
4. After that, /sunotoolkit just reopens your copy.

You can also bookmark the kit's link. It's a normal claude.ai page.

---

## 3. The first time you open it

- **Your rhyme dictionary gets built.** Claude builds a 50,000-word rhyme and syllable dictionary in your copy. If your Claude session can't run the build, the kit uses a smaller 5,000-word starter list. You can ask Claude to "build my rhyme dictionary" any time later.
- **Permission prompts.** The first time you save to your account, use the chat or use the Suggestor, Claude may ask if the page can do that. Say yes, or those parts won't work.
- **A sample song is loaded,** called "Porch Light (sample)," so you can try every tab before you write your own. Delete it from Songs whenever you like.

---

## 4. The top bar

- **Song picker:** switch between your songs. They're grouped by artist and album.
- **Light and dark switch:** next to the title. It remembers your pick on that device.
- **New song:** starts a blank song under the same artist and album, then takes you to Songs to name it.
- **Save:** saves right now. You don't have to press it, because songs save to your Claude account by themselves a few seconds after you stop typing. The note under the button tells you when it's done.

The six tabs stay at the top while you scroll. They follow the order most songs get made in.

---

## 5. The tabs, one by one

### Songs

**This song**
- **Artist or band, album or project, song title.** Changing the artist or album moves the song.
- **Save**, **Make a copy** (copies everything except the chat), and **Delete this song** (click twice to confirm).

**Artist profile**
One per artist: how they sing and talk, what they write about, images they keep coming back to, what they'd never use, their signature move, and their rhyme habits. The chat and the Suggestor read it on every song by that artist, so a whole album sounds like one person. It saves by itself.

**All songs**
Everything grouped by artist, then album. Search by title, artist or album. Click a song to open it.

### Write

This is home base. Your notepad is on the left and stays put. The tools are on the right: **Chat, Build backwards, Suggestor, Ideas** and **Rhymes.** On a phone, switch between **My lyrics** and **Tools** at the top.

**Lyric sheet**
- Write your lyrics here, with section tags in square brackets: `[Verse 1]`, `[Chorus]`, `[Bridge]`.
- The counter shows characters out of Suno's 5,000 limit.
- Everything else in the kit reads this sheet.

**Heart of the song**
This is the most important page in the kit. Fill it in before you write. Claude reads it every time, and it's what keeps lyrics from sounding generic.
- **This is the song for when...** Finish the sentence. If you can't, the song doesn't have a clear point yet.
- **What people will say about themselves when they post it.** The feeling someone "wears" when they share it ("I'm done being nice about it").
- **Title or hook phrase.** 2 to 6 words. The Feel check looks for it in your chorus.
- **The 15 seconds people will clip.** Usually the chorus or a post-chorus chant.
- **One place, person or time tied to the song.** Somewhere real.
- **What you see, hear, smell and touch there.** Write for 6 minutes without fixing anything. These real details go in your verses.
- **The one thing never said out loud.** What you (or the character) never admitted. It's often the best line in the song.
- **Something they actually said, word for word.** Real quotes sound like real life.
- **Accent, dialect or slang.** Leave it blank for plain everyday words. Fill it in for things like "light Appalachian, words like holler and reckon" or "current Atlanta slang."
- **Each section's job.** One line each: "V1 = how it broke. Chorus = the answer. Bridge = she won't heal."

**Notes**
Loose ideas, titles, lines you might use. Notes never go to Suno.

**Ask Claude (the chat)**
- Claude can see your lyric sheet, notes, Heart of the song, style box, Exclude list and the artist profile.
- **It won't change your words unless you ask it to.**
- When it writes lyrics, it follows the **Lyric Soul Method**: real details from your Heart of the song, a feeling that changes from section to section, verses that show the feeling instead of naming it, and no first-idea lines that could be in a thousand other songs. If your Heart of the song is thin, it asks you questions first.
- Under each answer: **Add to notes**, **Add to lyric sheet** or **Copy**.
- Starter buttons appear when the chat is empty, like "Run the soul interview with me," "Ask me questions to fill in the Heart of the song" and "Walk me through the 6-minute details exercise."
- Press Enter to send, Shift+Enter for a new line. **Clear chat** wipes the chat for this song.
- Each message uses your normal Claude usage, the same as a regular chat.

#### Build backwards

For writing a section from its last line up. Chorus first, then verses, then the bridge.

1. **Section and line count.** Pick what you're writing. You can add a note on what it has to do.
2. **The last line.** Type your own or press **Give me 5 last lines.** Go for the truest one, not the one that rhymes.
3. **Say it plain.** Tell what happens in the section like a voicemail to a friend, with no rhymes. Or press **Draft it for me** and fix what isn't true.
4. **Turn it into lines.** **Cut it into lines** turns your plain version into lyrics without trying to rhyme. Or press **I'll write them myself.** You can type over any line. **3 options** gives you other choices for a weak one.
5. **Rhyme, only if it helps.** Click a word, type one, or leave it blank, then press **Try a rhyme.** It offers new versions of one line at most. If the plain line is better, it says so. You can skip this step.
6. **Add to my lyrics and lock it.** If that section is already on your sheet, the button says Replace and tells you how many places it changes. The kit saves a version first, and **Undo** puts it back.

**Scene bank**
Small moments you could film, like "her mug still in my sink." Add your own or press **Find 12 scenes.** Tick 2 or 3 for the section you're on. The ones marked *yours* are ones you added or that came from your notes.

**Finished sections**
Lock a section and the Suggestor can't change it. The chat is told to leave it alone. You can still edit it by hand, and you can unlock it any time.

#### Suggestor

For when you're stuck.

1. **Pick the scope:**
   - **Whole song**
   - **One section:** click its name in the list.
   - **Pick lines:** click a section, then click the lines you want help with. **Pick another section** goes back.
2. **What kind of help:**
   - **A fresh idea** (anything goes)
   - **Story pass:** every section does its job and moves the story forward
   - **Image pass:** real details and fresh comparisons
   - **Soul pass:** lines that name a feeling get shown instead, and lines that could be in any song get rewritten
   - **Word pass:** cliches, AI-sounding words, filler, plain talk
   - **Sound pass:** stresses, syllables, line lengths
   - **Rhyme pass:** fresher rhymes without bending the meaning. Do this one last.

   When revising, go in that order: story, images, soul, words, sound, rhyme.
3. **What you're looking for** (optional): "angrier," "a twist at the end," "more internal rhyme." Leave it blank and Claude makes the call.
4. Press **Suggest.** The suggestion shows underneath. **Words and tags that changed are in red.** A "why" line explains the change.
5. **Refresh suggestion** gives a completely different take, not a small edit.
6. **Use this suggestion** puts it on your lyric sheet. Nothing changes until you click it. **Undo** reverses it, and the kit saves a version first.

If you edit your lyrics after getting a suggestion, the kit asks you to suggest again, so it never pastes over the wrong lines.

#### Ideas

- **Break down a song I like:** its shape and how the feeling builds, never its words
- **Break down an artist I like:** their habits, plus a style box draft with no names in it
- **One song's story, another song's sound:** a new song from two you like
- **Turn a journal, poem or article into lyrics:** paste any text
- **Fresh metaphors:** five, each with a sample line. Add a job or hobby you know well and it pulls from that
- **Find the good lines in my rambling:** paste two minutes of unedited talk and get your best phrases back word for word
- **I'm stuck, give me blanks to fill in:** eight easy sentences to finish
- **Two verses, two feelings:** same topic, two moods

**Add to notes** sends the result to your notes, where the chat, Suggestor and Build backwards can read it. Song and artist breakdowns come from what Claude already knows. It can't hear the track, so double-check anything you plan to rely on.

#### Rhymes

- Type a word to get:
  - **Perfect rhymes:** same vowel and ending sound
  - **Two-syllable rhymes:** the last two vowel sounds match. Great for rap and big hooks.
  - **Three-syllable rhymes:** the last three vowel sounds match. The hardest-hitting kind. These only show up for longer words that have them.
  - **Near rhymes:** same vowel, different ending. Fresher and less predictable.
- Every group is split into **1, 2, 3 and 4+ syllable** piles, with the most common words first.
- Click any word to look up its rhymes.
- Names and places are in their own pile at the bottom.
- A word not in the dictionary gets "same spelling at the end" guesses instead.

**My words**
Slang, names and made-up words aren't in any dictionary. Add one with a word it sounds like:
- *rizz* sounds like *his*
- *lunacrux* sounds like *moon a box* (the sound-alike can be several words)

The rhyme finder and syllable counts then know it. My words save to your account and work on every song. Click a word in the list to remove it.

### Structure

Switch between **Length** and **Energy and tags** at the top.

#### Length

See how long the song will run before you spend credits. The plan follows the sections in your lyrics until you change something, so it matches the length on Check.
- The **tempo bar** (BPM, beats per bar, beat type, beat feel, target length) shows up on this tab and on Check.
- **Start from a genre layout:** 58 layouts, from modern pop to bluegrass to deathcore. Tick "Also set the usual BPM, meter and feel" to fill the tempo bar too.
- **Follow my lyrics again:** shows up once you've made your own plan. It goes back to reading your lyric sheet. Sections with no words get typical lengths (drops 16 bars, intros and outros 8, breaks 4).
- Change any section's bars, add sections or remove them. The total, the time each section starts and a color strip update as you go.
- The big number is the estimated length, with how far you are from your target.
- **Odd meters:** for 7/8, set beats to 7 and the beat to "eighth note."
- **Half-time feel** (trap, dubstep) makes a 140 BPM song feel like 70, so the words have more room.

BPM is a hint to Suno, so real songs land a little off. Use the plan to decide how many sections fit, then set Suno's Duration to match.

#### Energy and tags

**Energy map**
- One slider per section, from 1 (near silent) to 5 (everything at once). It starts with a guess based on the section names.
- The bar chart shows the shape of the song.
- **Warnings:** everything at the same level, a chorus that doesn't lift above its verse, a bridge as big as the chorus, the last chorus not being the peak, or nothing quiet after the first chorus.
- **Put these energy levels into the tag picks below** fills in each section's Energy pick.

**Section tags**
- One card per section, showing its first line.
- Pick a **voice** (belted, whispered, rapped, deadpan...), an **energy** level, **instruments** (type or pick from the list) and **anything else.**
- The preview shows the finished tag, like `[Verse 1: sung low and close, sparse, acoustic guitar]`. It warns you if a tag asks for an instrument your style box doesn't mention.
- **Add these tags to my lyrics** rewrites only the `[section]` lines. **Your words never change.** **Undo** puts it back, and the kit saves a version first anyway.

### Sound

**What should it sound like?**
Fill in any of the three, in any mix:
- **Genre or mix:** type anything, like "mariachi dubstep fusion" or "80s rock."
- **Inspiration:** an artist or band. The name never goes in the style box, since Suno may block it. Claude describes the tempo, voice, instruments and mix instead.
- **Feeling:** pick up to 3 from 58, or choose **Something else** and type your own. Each one shows what it often sounds like.

**Write my style** gives you a style box, an Exclude list and a BPM. Nothing changes until you press **Use this style**, and the kit saves a version first if you already had a style. **Try a different one** gives a new take, and **Undo** puts the old one back. Claude works from what it knows about an artist and can't hear the songs, so trust your ears.

**Style box**
- Write the style as plain sentences in this order: **genre, voice, beat, players, arc, mix, mood.** No labels.
- Hard limit **900 characters**, spaces included. The counter turns red if you go over.
- No artist names, no parentheses, and no "no drums." Things you don't want go in Exclude.
- **Check it against my tags** jumps to the Check tab.

**Fusion maker** (click to open)
Builds a style box for you.
1. Pick a **lead genre** (owns the beat and mix) and a **second genre** (adds color), or set the second to None.
2. **Build a band:** each row is an instrument and its job, like "walks in the verses" or "takes the drops." About 150 instruments in 10 groups, or choose Other and type your own. Add or remove rows.
3. Fill in the voice (or tick Instrumental), BPM, key, feel, arc, mix and mood. They all start filled in.
4. **Use as my style box** copies it into the style box. **Add its Exclude list** adds matching Exclude items.

The Fusion maker has its own BPM box, so it never changes your song's tempo.

**Suno settings**
- **Presets:** Precision (most songs), Exploration, Long song or cover, Loop or background track, and Free plan sketch.
- **Fields:** Model, Variety, Style Influence, Weirdness, Max Mode, Duration, Vocal Gender and Instrumental.
- **Hints show up when they matter.** For example, if your plan runs over 2 minutes and Max Mode is off, or if Variety is above 0 (which lets Suno rewrite your style).
- Keep **Variety at 0** to keep your style exactly as written. Max Mode costs more credits.

**Exclude**

- **Tick boxes** for the 20 most common problems, in four groups: music box or toy bells, a man's or woman's voice sneaking in, vocals buried in reverb, auto-tune, yodeling, harsh noise, trap hi-hats, and more. Each one adds a set of plain items. Untick to remove them.
- **Add your own** items. Any "no" you type gets dropped, since Exclude only needs the item.
- The counter shows about 1,000 characters (Suno's form limit, not official).
- **Warnings** show when you exclude something your style box or tags ask for. Suno gets mixed signals.

### Check

The buttons at the top show how many notes each part has. Click one to jump there.

**Lyric check (the red pen)**
- Every sung line gets a syllable count. Red means Suno will probably rush it at this tempo.
- Notes for: too many words, ending on a weak word ("the," "of"), "-er" endings that get swallowed, directions in parentheses (parentheses get sung), count-ins like "1, 2, 3," and spelled-out letters.
- Rhyme letters (A, B, C...) show each section's rhyme pattern. A letter with * is a near rhyme.
- Section lengths in bars and time, plus a total.
- The side panel shows the right syllable range for verse and chorus lines at your tempo.

**Style, tags and Exclude**
Catches the things that confuse Suno:
- A style box over 900 characters, or with labels, parentheses, "no X" negatives, or artist references
- Feeling words that give Suno nothing to play ("epic," "emotional")
- **Clashes:** the style says "dry vocal" but a tag asks for reverb, a female voice vs. a male tag, soft vs. screaming, and similar pairs
- Instruments your tags ask for that the style never mentions
- Tags so long Suno might sing them
- The same thing in both your Exclude list and your style or tags
- Instrumental ticked while your tags ask for singing
- **Conflicts:** two tempos in the style with no plan for the change, lo-fi plus crisp or polished, lo-fi with no texture named, or two deliveries in one tag (whisper and rap at once)

**Feel check**
Checks meaning, flow and feeling. Rhyme comes last.
- The Heart of the song premise is missing
- Cliche openers ("Here I am"), worn-out phrases ("break my heart," "set me free") and worn rhyme pairs (fire/desire)
- AI-sounding words (neon, ember, tapestry, "echoes of," "stars align")
- Vague words (things, everything) and generic words (sad, good, smile)
- Lines that tell the feeling instead of showing it ("I feel so lost"), and verses that name a feeling at all (sad, broken, lonely, empty)
- Three or more "like" comparisons stacked in one section
- Old-timey words (thee, 'tis) unless your Heart of the song asks for them
- "I do believe" filler, and backwards word order bent for a rhyme ("the night so cold")
- "Yeah yeah" padding in verses
- Every line in a verse starting the same way, or all the same length
- Verse 2 repeating verse 1
- The hook missing from the chorus's first or last line, or a chorus that's too long
- Timing: first chorus after about 1:00, nothing new after the second chorus, the chorus showing up too many times, or a song over about 3:30 (our usual cap: 2:30-3:00 for viral songs, up to 4:00 for ballads, metal and club tracks)

**Things only you can judge:** a tick list for the hum test, a quotable caption line, the clip working alone, making sense to a stranger, reading it out loud, comparisons that earn their place, verses that sound like talking, no key line that could be in a thousand other songs, a real detail in every verse, a feeling that moves, and one thing left unsaid.

### Suno

**Copy buttons**
There's one for each box on Suno's Create page: settings, lyrics, style and Exclude. Copy a box, paste it in Suno, then come back for the next one. You set the settings by hand under More Options. The page warns you if your lyrics or style are too long. **Copy everything as one block** is there for pasting into a chat or your own notes.

**Suno run notes**
After each Suno generation, write what happened and what you'll change, then mark it **It worked**, **Close** or **It missed**. This becomes the song's history, so you can see what fixed what.

**Versions**
- **Save a version** any time, and give it a name like "before the bridge rewrite."
- The kit also saves one by itself right before the Suggestor, the tag helper or a restore changes your lyrics.
- **View** shows an old version with words that differ from now in red, plus the old style or Exclude if they changed.
- **Restore** brings it back. Your current version gets saved first, so nothing is lost.
- The kit keeps the last 20. Automatic ones get dropped first.

---

## 6. A full walkthrough: idea to Suno

1. **Songs.** Press New song and name it. Set the artist and album. Fill in the artist profile if it's a new artist.
2. **Write: Heart of the song.** Fill in every box you can. Use the chat's "Run the soul interview with me" if you're stuck.
3. **Write: the lyrics.** Use the lyric sheet, or Build backwards one section at a time. Ask the chat for help when you need it. It won't touch your words unless you ask.
4. **Structure: Length.** Set the BPM and target length and see if the song fits.
5. **Sound.** Write the style box, or build one with the Fusion maker. Pick a settings preset. Tick anything in Exclude you've had trouble with before.
6. **Structure: Energy and tags.** Set the energy map, choose voices and instruments, then add the tags.
7. **Check.** Fix the red-pen notes, then the clashes, then the Feel check. Go through the "only you can judge" list.
8. **Write: Suggestor** (optional). Run passes on weak spots: story, then images, soul, words, sound, rhyme.
9. **Suno.** Copy each box into Suno and generate.
10. **Listen.** Write what happened in **Suno run notes.** Change one or two things at a time, and use Suno's section and lyric edits instead of regenerating the whole song.

---

## 7. Suno rules the kit follows

- **Square brackets are directions.** `[Chorus: belted, full band]`
- **Parentheses get sung.** Only use them for sung backing vocals or ad-libs: `(yeah)`
- **Style box:** plain sentences, genre first, 900 characters max, no artist names, no negatives.
- **Exclude:** plain items, no "no."
- **Variety 0** keeps your style exactly as written.
- **Max Mode** for songs over about 2 minutes, covers, or when consistency matters. It costs more credits.
- **Lyrics box:** 5,000 characters.
- **No conflicts.** Contrast is fine when each opposite belongs to a different section ("whispered verses, belted chorus"). Opposites with no place ("whispered and belted") get averaged into mush.
- **Say what changes,** not "more energy": drums go double-time, bass doubles the kick, the choir joins.
- **Tempo or meter changes:** name both in the style and tag the exact spot.
- Tags and styles tip the odds. They don't force anything. Suno is still guessing.

---

## 8. The other commands in the plugin

- **/sunotoolkit:** opens, updates or resets your kit.
- **Songwriter (suno-songwriter):** ask Claude in any chat to build a style, Exclude list, tags or settings for a song, or to fix a song that went wrong. It follows the same rules as the kit, and only writes lyrics when you ask.
- **Rhyme builder (rhyme-builder):** ask Claude to "build my rhyme dictionary," "rebuild the rhyme list," or "add these words to my rhyme dictionary." It can build any size, and add a list of slang lines like `rizz = his`.

---

## 9. Saving, devices and privacy

- Songs, artist profiles and My words save to **your** Claude account by themselves. They show up on any device where you're signed in.
- **Two devices at once:** if a song was changed in both places, the one you're on wins and the other copy goes under Versions on the Suno tab. Nothing gets thrown out.
- Your kit is **private** to you unless you share it from the page's Share menu.
- Nobody else, including the plugin's creator, can see your songs.
- The chat and the Suggestor run on your normal Claude usage.

---

## 10. Updating the kit

When a new plugin version comes out:
1. Install the new plugin.
2. Type **/sunotoolkit.** Claude sees your copy is older and offers to update it.
3. Say yes. Your songs, profiles and words are safe, because they're stored in your account, not in the page.

To start over completely, delete the kit from your artifacts and run /sunotoolkit again. Your saved songs come back when you open the new copy.

---

## 11. Troubleshooting

**The chat or Suggestor says it only works inside Claude.**
Open the kit from claude.ai or the Claude app, not from a downloaded file.

**"Couldn't reach your account. Saved in this browser for now."**
You're signed out, offline, or you said no to the permission prompt. Your work is safe in this browser, and it goes up the next time the kit can reach your account. You can also sign in and press Save.

**Rhymes are thin, or common words are missing.**
You're probably on the 5,000-word starter list. Ask Claude to "build my rhyme dictionary."

**"Couldn't load the word list."**
The dictionary files are missing from your copy. Ask Claude to "build my rhyme dictionary," or run /sunotoolkit and accept the update.

**A man's voice took the chorus (or the wrong voice showed up).**
On Sound, tick "A man's voice sneaking in." Set Vocal Gender in the settings. Say the voice clearly in the style's voice sentence.

**Toy bells or a music box keep showing up.**
Tick "Music box or toy bells" on Sound. Words like "doll-like," "twinkling" or "icy arpeggio" in your style can pull bells in. Name the real instrument instead ("dark analog synth arpeggio").

**Suno sang my directions.**
They're probably in parentheses. Move them into [square brackets]. The red pen flags these.

**The song keeps coming out too long or too short.**
Check Length on the Structure tab, then set Duration in Suno to match. Cut verse lines before cutting chorus repeats.

**Suno flattened my odd meter into 4/4.**
Describe the groove in words in the style ("lopsided 7/8 groove counted 2+2+3"), raise Weirdness to about 55-65%, or try v6.1-wild.

**I accepted a suggestion and want my old lyrics back.**
Press Undo right away, or go to Versions on the Suno tab and restore "Before a Suggestor change."

---

## 12. Version history

- **0.52:** genre, inspiration and 58 feelings that write your style for you.
- **0.51:** six tabs instead of 12, lyrics and tools side by side, a copy button for each Suno box, auto-save, light and dark, Build backwards with plain talk before rhyme, Ideas, section locks, and a songwriter skill that works on its own.
- **0.50:** the Lyric Soul Method (soul interview, show don't name, kill the first draft, genre voice, subtext, soul check), two new Heart of the song boxes, a Soul pass in the Suggestor, no-conflict rules and checks, and a 3:30 length cap in the Feel check.
- **0.40:** updated for Suno v6.1: new model menu (v6.1 first), new Weirdness defaults (30-40% normal, 40-50% fusions), Copy all now follows Suno's page order, and the chat knows the tested pitfalls and the new ending.
- **0.30:** this help guide, version and credit added to the kit, plugin and readme.
- **0.20:** rhyme dictionary built on install and loaded in small pieces, rhymes grouped by syllable count, three-syllable rhymes, My words, the rhyme builder, and the songwriter skill.
- **0.10:** first plugin release of the Suno Song Kit (For 6.0).

---

Suno Song Kit (For 6.1), version 0.52 (beta)
Created by Christopher Rowe, zombieradish@gmail.com

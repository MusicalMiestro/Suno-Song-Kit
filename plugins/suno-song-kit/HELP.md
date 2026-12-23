# Suno Song Kit (For 6.1): Help

Version 0.63 (beta)
Created by Christopher Rowe, zombieradish@gmail.com

This guide covers everything in the kit: how to install it, what every tab does, a full walkthrough from idea to Suno, and what to do when something goes wrong.

---

## Contents

1. What the kit is
2. Installing and opening it
3. The first time you open it
4. Using the kit
5. Suno rules the kit follows
6. The other commands in the plugin
7. Saving, devices and privacy
8. When the kit itself has a problem
9. Updating the kit
10. Version history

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
4. After that, /sunotoolkit opens your copy right away and gives you the link. If your app only shows a card, press the card or the link.

You can also bookmark the kit's link. It's a normal claude.ai page.

---

## 3. The first time you open it

- **Your rhyme dictionary gets built.** Claude builds a 50,000-word rhyme and syllable dictionary in your copy. If your Claude session can't run the build, the kit uses a smaller 5,000-word starter list. You can ask Claude to "build my rhyme dictionary" any time later.
- **Permission prompts.** The first time you save to your account, use the chat or use the Suggestor, Claude may ask if the page can do that. Say yes, or those parts won't work.
- **A sample song is loaded,** called "Porch Light (sample)," so you can try every tab before you write your own. Delete it from Songs whenever you like.

---

## 4. Using the kit

This is the same text as the Help tab inside the kit.

### Start here

#### What this kit does

The Suno Song Kit helps you write a song and prepare it for Suno v6.1.

The kit does not make audio. You copy the text from the kit, and Suno makes the song.

The kit has eight tabs. Each tab has a list of its sections.

- **Songs** keeps your songs, albums and artists.
- **Write** has your lyrics and the tools that help you write.
- **Structure** shows the song length and the section tags.
- **Sound** makes the style box and the Exclude box.
- **Check** finds problems before you use credits in Suno.
- **Suno** has the settings and the text that you copy into Suno.
- **Troubleshooting** helps you when a song comes out wrong.
- **Help** has these instructions.

#### Make your first song

1. Open the **Songs** tab.
2. Select **New song**.
3. Type the artist, the album and the song title.
4. Open the **Write** tab.
5. In **How it's sung**, tell the kit how the singer sings the song.
6. Type or paste your lyrics on the **Lyric sheet**.
7. Put a section name in square brackets above each part. Example: [Verse 1]. If you forget, select **Add the brackets**.
8. Open the **Sound** tab. Type a genre and select a feeling.
9. Build your band. Then select your production and mix.
10. Select **Write my style**. Read the result. Then select **Use this style**.
11. Open the **Check** tab. Read the notes and correct the problems.
12. Open the **Suno** tab. Copy each box into the same box in Suno.
13. Listen to the song in Suno. Then write a run note on the **Suno** tab.

#### Move to a section quickly

1. Select the small arrow next to a tab name. A list opens.
2. Select a section in the list. The kit opens the tab and moves to that section.

With a mouse, you can also hold the pointer on a tab to open the list.

Push **Esc** on the keyboard to close the list.

#### Type in a box or select from its list

Many boxes on the **Sound** tab have a small arrow. You can type in these boxes, or you can select from the list.

1. Select the box. The list opens.
2. Type some letters. The list shows only the items that contain those letters.
3. Select an item. If the item is not in the list, type your own words.

The kit uses your own words as you typed them.

On a keyboard, use the arrow keys to move in the list. Push **Enter** to select an item.

#### Claude usage

Some buttons send your song data to Claude. These buttons use your normal Claude usage.

These tools use Claude: Chat, Troubleshooting chat, Suggestor, Build backwards, Ideas, Write my style, Style tweaker and Swap it in with Claude.

All other tools work in the page. They do not use your Claude usage.

> **Note:** The Suggestor, Write my style and the Style tweaker can ask Claude a second time. They do this when the first answer breaks a rule.

> **Note:** The first time you use a Claude tool, a window can ask for permission. Select the option that lets the page use Claude.

### Songs tab

#### Find and open a song

The kit keeps each song below an artist and an album.

1. Open the **Songs** tab.
2. Type part of the title, artist or album in **Find a song**.
3. Select the song. The kit opens it on the **Write** tab.

You can also use the song list at the top of each tab.

#### Change the title, album or artist

1. Open the song.
2. Open the **Songs** tab.
3. Type the new name in **Artist or band**, **Album or project** or **Song title**.

The kit moves the song to the new artist or album.

#### Copy or delete a song

To make a copy, select **Make a copy**. The copy has the same lyrics, style and settings, but it has no chat.

> **Caution:** Before you delete a song, make sure that you do not need it. You cannot get a deleted song back.

1. Select **Delete this song**.
2. In less than 4 seconds, select the button again.

#### Artist profile

The artist profile tells Claude how an artist sings, talks and writes. Claude reads it for each song by that artist.

1. Open a song by the artist.
2. Open the **Songs** tab.
3. Find the **Artist profile** panel.
4. Type in the boxes that you know. You can keep a box empty.
5. Select **Save profile**.

#### How the kit saves your work

The kit saves your song a few seconds after each change. The text below the song list shows the save status.

Your songs stay in your Claude account. You can open them on a different device.

New songs and profiles show without a reload.

1. If a song or an artist does not show, open the **Songs** tab.
2. Select **Refresh**.

> **Note:** If you change one song on two devices, the kit keeps the two copies. Look for the other copy in **Versions** on the **Suno** tab.

### Write tab

#### How it's sung

This box tells the kit about the vocal. Example: "Slow, long notes at the end of each line."

All Claude tools read this box.

The kit also uses it for the song length. Words such as "slow", "drawn out" and "held" make each line longer.

#### Lyric sheet

The lyric sheet contains the words that Suno sings.

- Put directions in [square brackets]. Suno reads them but usually does not sing them.
- Put backing vocals in (parentheses). Suno sings these words.
- Put a blank line between sections.

> **Caution:** Do not put directions in parentheses. Suno will sing them.

> **Caution:** Blank lines in a section can cause gaps in the song. Use them only if you want a pause.

> **Note:** Suno permits 5,000 characters. If your lyrics have more than approximately 3,000 characters, Suno can skip lines.

#### Heart of the song

This page has questions about the meaning of the song. Your answers help Claude write lines that sound like you.

1. Select **Heart of the song**.
2. Answer the questions that you can. Use real details from your life or from your character.

Suno does not get this text.

#### Notes

Use this page for ideas, titles and lines that you do not use yet.

Claude reads your notes. Suno does not get them.

#### Chat

Use the chat to ask Claude a question about your song.

Claude can see all the data that you typed for the song.

1. Type your question.
2. Select **Send**.
3. Below an answer, select **Add to notes**, **Add to lyric sheet** or **Copy**.

Claude does not change your lyric sheet. Only you can add text to it.

#### Suggestor

The Suggestor gives you a new version of the song, one section or some lines.

1. Select **Whole song**, **One section** or **Pick lines**.
2. If necessary, select the section and the lines.
3. In **How much can it change?**, select a level.
4. In **What you're looking for**, tell Claude what you want.
5. Select **Suggest**.
6. Read the result. New or changed words are red.
7. Select **Use this suggestion** to put the result on your lyric sheet.

The four levels are:

- **Keep my words:** Claude adds or changes only the tags. Your words cannot change.
- **Light touch:** Claude changes a small number of words. The number of lines stays the same.
- **Add missing parts:** Claude writes new sections. Your lines do not change.
- **Rewrite it:** Claude can change all the words in the part that you selected.

To get a different result, select **Refresh suggestion**. To go back, select **Undo**.

Select **See what Claude knows about this song** to read the data that Claude gets.

#### Rhyme plan

A rhyme plan tells the kit which lines must rhyme in each stanza.

All verses use the same plan. All choruses use the same plan.

1. Find **Rhyme plan** in the Suggestor. You can also find it on the **Check** tab.
2. Select a plan. Example: **2 and 4 rhyme**.
3. To make your own plan, select **My own**. Then type letters.

Lines with the same letter must rhyme. The letter X means that the line does not rhyme. Example: XAXA.

**Auto** finds the rhymes that you have. It does not show errors.

> **Note:** The kit reads two pairs of lines as one stanza of four lines. It divides a long block into groups of four lines.

#### Build backwards

With this tool, you write the last line of a section first. Then you write the lines that go before it.

1. Select a section and the number of lines.
2. Type the last line, or select **Give me 5 last lines**.
3. In **Say it plain**, write what occurs in the section. Do not use rhymes.
4. Select **Cut it into lines**.
5. Change the lines that you do not like. Select **3 options** to get other lines.
6. If you want a rhyme, select a rhyme word. Then select **Try a rhyme**.
7. Select **Add to my lyrics and lock it**.

The **Scene bank** keeps small moments for your song. Select 2 or 3 moments for each section.

#### Lock a section

A lock tells Claude that a section is complete.

1. Open **Build backwards**.
2. Find **Finished sections**.
3. Select **Lock** next to the section.

The Suggestor cannot change a locked section. You can change it yourself on the lyric sheet.

#### Ideas

Use this tool when you do not know what to write.

1. Select what you want to do. The text below the list tells you what the choice does.
2. Type in the boxes.
3. Select **Go**.
4. Send the result to your notes, or copy it.

#### Rhymes and My words

1. Type a word. The kit shows perfect rhymes and near rhymes.
2. Select a rhyme to see its rhymes.

If the dictionary does not have a word, add it in **My words**.

1. Type the new word.
2. Type a word that has the same sound.
3. Select **Add word**.

### Structure tab

#### Length

This section shows how long the song is. The kit calculates it from the tempo and the sections.

1. Type the BPM, the beats in each bar and the target length at the top.
2. Read the total time. The kit tells you if the song is too short or too long.
3. To make your own plan, change the bars, or select a genre layout.
4. To go back to your lyrics, select **Follow my lyrics again**.

If your style box has a different BPM, a note shows at the top. Select the button in the note to use that BPM.

> **Note:** The time is an estimate. Suno does not follow the BPM exactly.

#### Energy map

The energy map shows how large each section feels. Level 1 is almost silent. Level 5 is full power.

1. Move the control for each section.
2. Read the notes. They tell you if the song has too little contrast.
3. Select **Put these energy levels into the tag picks below**.

#### Section tags

Tags tell Suno how each section must sound. This tool changes only the lines in square brackets.

1. Find the section.
2. Select the voice and the energy.
3. Type the instruments. Use only instruments that are in your band.
4. Select **Add these tags to my lyrics**.

To remove the change, select **Undo**.

> **Caution:** Do not use tags that have only one word, unless the word is a section name. Suno can sing them.

### Sound tab

#### What should it sound like?

This section gives Claude the main idea of the sound.

1. Type a genre or a mix of genres.
2. Type an inspiration. This can be an artist or a band.
3. Select a maximum of 3 feelings.

> **Note:** The kit does not put artist names in the style box. Suno can block them. Claude describes the sound.

#### Build a band

Use this section to tell Suno which instruments to use. The band contains only the instruments that you add.

1. Select **Add instrument**, or select a band in **Start from a band**.
2. In **Instrument**, type or select the instrument.
3. In **Usage**, tell the kit what the instrument does. Example: Strum-picked.
4. In **When**, tell the kit where the instrument plays. If the box is empty, it plays in the whole song.
5. In **Volume**, select **Up front**, **Normal** or **In the back**.
6. In **Sound**, add a maximum of 3 amps, effects or styles. For a clean sound, select **No effects**.
7. Do steps 1 to 6 again for each instrument.
8. To close an instrument, select its name. Select the name again to open it.
9. Below the band, select the instruments that you do not want. The kit puts them in the Exclude box.
10. Put the band in your style box.

There are two procedures to put the band in your style box:

- If your style box does not name instruments, select **Add to my style box**.
- If your style box names other instruments, select **Swap it in with Claude**.

If you change the band later, select **Update it in my style box**.

> **Note:** Use 2 to 4 instruments for a clear result. If you use more, Suno can lose some of them.

> **Note:** Suno can add an instrument that you did not select. Put that instrument in the Exclude box and try again.

#### Two parts for one instrument

You can use the same instrument two times. Example: a rhythm guitar and a lead guitar.

1. Add an electric guitar. In **Usage**, select **Rhythm**.
2. Select **Copy** on that instrument.
3. In the copy, change **Usage** to **Lead**.
4. Give each guitar a different sound.

#### Production and mix

Production is how the recording sounds. Mix is the position and the volume of each part.

1. Select a mix in **Start from a mix**, or fill the boxes yourself.
2. Fill only the boxes that are important to you. Use 3 to 5 boxes.
3. Read the notes below the boxes. They tell you if two choices do not agree.
4. Select **Add to my style box** or **Swap it in with Claude**.

The boxes are:

- **Overall sound:** how clean or rough the recording is.
- **Era:** the years that the sound comes from.
- **Vocal spot:** how near the singer sounds.
- **Vocal effects:** the effects on the voice.
- **Room and reverb:** the size of the room.
- **Width:** how far the sound goes to the left and to the right.
- **Low end:** the bass and the kick drum.
- **Loud and quiet:** how the volume changes in the song.
- **Texture:** small noises below the music. The maximum is 3.

> **Caution:** Do not type words such as "no reverb" in these boxes. Suno can add the item. Put the item in the Exclude box.

#### Write my style

Claude writes your style box and your Exclude box from the parts that you completed.

1. Complete the idea, the band and the mix first. You can keep a part empty.
2. Read the line that starts with "Using". It shows what Claude uses.
3. To change the singer, select **Change it on the Suno tab**.
4. Select **Write my style**.
5. Read the result. Then select **Use this style** or **Try a different one**.

To go back, select **Undo**.

#### Style counter

When you cannot see the style box, a small counter shows at the bottom of the **Sound** tab.

It shows the number of characters in the style box and the number of items in the Exclude box.

Select the counter to go to the style box. Select **Undo** to remove the last style change.

#### Style box

The style box tells Suno how the full song must sound.

Write full sentences in this order: genre, voice, beat, instruments, changes, mix and mood.

- Use a maximum of 900 characters. The kit shows the number.
- Do not use artist names.
- Do not use labels such as "Genre:".
- Do not write what you do not want. Put it in the Exclude box.

Select **Check it against my tags** to find words that do not agree.

#### Style tweaker

Use the tweaker when most of the style is good and one part is not.

1. Select each sentence that you like. This locks the sentence, and Claude cannot change it.
2. In **What's off?**, type the problem. You can also select one or more quick buttons.
3. Select **Tweak it**.
4. Read the result. Changed words are red.
5. Select **Use this tweak** or **Try a different one**.

If you wrote a run note, select **Fix it from my last Suno run**. Claude reads the newest note and corrects that problem.

To go back, select **Undo the last style change**.

> **Note:** The tweaker changes only one or two sentences. Then you can hear which change made the difference.

#### Fusion maker

The Fusion maker mixes two genres. It does not use Claude.

1. Open **Build a style with the Fusion maker**.
2. Select the lead genre. This genre controls the beat and the mix.
3. Select the second genre. This genre adds color.
4. Change the voice, the BPM, the key and the other boxes.
5. Select **Use as my style box**.

> **Caution:** This button replaces all the text in your style box. To get the old text back, select **Undo the last style change**.

If you built a band, the Fusion maker uses your band. If you did not, it uses the usual instruments of each genre.

#### Exclude box

The Exclude box lists what you do not want in the song.

1. Type an item in **Add your own**. Do not type the word "no".
2. Select **Add**.

You can also use **What keeps sneaking in?** on the **Troubleshooting** tab. Select a problem, and the kit adds the correct words.

> **Note:** Use 5 or 6 items. If the list is too long, select **Trim it**.

Do not exclude an item that is in your style box.

### Check tab

#### Red-pen notes

This section examines each line of your lyrics.

- The number on the left is the number of syllables.
- A number such as 6-7 means that you can sing a word in two ways. Example: "fire".
- The letter on the right shows the rhyme. Lines with the same letter rhyme.
- A letter with * is a near rhyme. A dash means that the line does not rhyme.
- Red text shows a possible problem.

Correct the red notes that you agree with. You do not have to correct all of them.

#### Style, tags and Exclude

This section compares the style box, the tags and the Exclude box. It finds words that do not agree.

Example: the style tells Suno to use a soft voice, but a tag tells the singer to scream.

Correct these problems before you go to Suno.

#### Feel check

This section looks for weak lines, old rhymes and words that many songs use.

These notes are advice. Your decision is more important.

The last list has questions that only you can answer. Select each item when it is true.

### Suno tab

#### Settings

You must set these controls yourself in Suno, below **More Options**.

1. Select a preset. **Precision** is correct for most songs.
2. Change the settings if necessary.
3. Set the same values in Suno.
- **Model:** the version of Suno that makes the song.
- **Variety:** keep this at 0. Then Suno does not change your style text.
- **Style Influence:** how closely Suno follows your style box.
- **Weirdness:** how unusual the result can be.
- **Max Mode:** set this to On for songs of more than 2 minutes. It uses more credits.
- **Duration:** the length of the song.
- **Vocal Gender:** the gender of the singer.
- **Instrumental:** select this for a song with no singer.

#### Copy your song into Suno

1. Read the notes at the top of the **Suno** tab. Correct the red notes.
2. Select **Copy lyrics**. Paste the text into the lyrics box in Suno.
3. Select **Copy style**. Paste the text into the style box in Suno.
4. Select **Copy Exclude**. Paste the text into the Exclude box in Suno.
5. Set the settings in Suno.
6. Make the song in Suno.

Two controls change only the text that you copy. Your lyric sheet stays the same.

- **Leave out blank lines inside sections when I copy:** use this if Suno puts gaps in a section.
- **Leave out dots at the ends of lines when I copy:** use this if the singer goes too fast or yodels.

**Copy everything as one block** is for your own notes. Do not paste it into Suno.

#### Suno run notes

Write a note after each try in Suno. Claude reads your last 3 notes.

1. In **What happened in Suno**, write what you heard.
2. In **What you'll change**, write your next step.
3. Select **It worked**, **Close** or **It missed**.
4. Select **Add note**.

#### Versions

A version is a copy of your lyrics, style and Exclude box.

The kit saves a version before a tool changes your lyrics or your style. It keeps 20 versions for each song.

1. To save your own version, type a name. Then select **Save a version**.
2. To see a version, select **View**. Red words show what is different from your lyrics now.
3. To go back to a version, select **Restore**.

### Troubleshooting tab

#### Ask Claude about a problem

Use this chat when a song comes out wrong. Claude cannot hear the song. It can read all the data for the song.

1. Open the **Troubleshooting** tab.
2. Type what you heard and where you heard it. Example: "A sax starts in the second chorus."
3. Select **Send**.
4. Read the answer. If Claude asks a question, answer it.
5. Select a button below the answer to use the fix.

The buttons can do these things:

- Put an item in the Exclude box.
- Send a change to the Style tweaker.
- Change a setting on the **Suno** tab.
- Save the problem and the fix as a run note.

> **Note:** Change only one thing. Then try the song again.

#### Quick fixes

This list has common problems and their fixes. It does not use Claude.

1. Select a problem.
2. Do the first step. Then listen to the song again.
3. If the problem stays, do the next step.

The text below each problem tells you where the fix comes from. Some fixes come from other users. Test those fixes before you trust them.

#### What keeps sneaking in?

Use this list when Suno adds the same thing again and again.

1. Select each item that you hear and do not want.
2. The kit puts the correct words in the Exclude box.
3. To remove the words, select the item again.

### Fix a problem

#### Suno adds an instrument that you do not want

1. Put the instrument in the Exclude box.
2. Make sure that the style box and the tags do not name it.
3. Make sure that your band is in the style box.
4. Try the song again.

#### Suno sings your directions

1. Find the directions on the lyric sheet.
2. Put them in [square brackets], not in (parentheses).
3. Make each tag less than approximately 15 words.
4. Do not use a tag that has only one word, unless it is a section name.

#### The wrong singer sings

1. Set **Vocal Gender** on the **Suno** tab. Set the same value in Suno.
2. Describe the singer in the style box.
3. Open the **Troubleshooting** tab. In **What keeps sneaking in?**, select the voice that you do not want.

#### The vocal goes too fast

1. Open the **Check** tab. Find lines with a red syllable note.
2. Make those lines shorter, or divide them into two lines.
3. In **How it's sung**, write that the vocal is slow.
4. Add a tag such as [Slow, long held vocal] below the section name.

#### The result sounds different from your idea

1. Write a run note. Tell the kit what is wrong.
2. Open the **Style tweaker**.
3. Lock the sentences that work.
4. Select **Fix it from my last Suno run**.
5. Change only one or two things. Then try the song again.

#### A Claude tool does not work

1. Make sure that you opened the kit in Claude. The tools do not work in a copy of the page.
2. If a message says "Too many requests", wait 1 minute. Then try again.
3. If a message says that Claude is not allowed, reload the page. Then permit the page to use Claude.
4. If the answer is garbled, select the button again.

#### You lost some words

1. Select **Undo** on the tool that you used.
2. If **Undo** does not show, open **Versions** on the **Suno** tab.
3. Find the version from before the change.
4. Select **View** to make sure that it is correct.
5. Select **Restore**.

### Words in this kit

#### Word list

- **BPM:** beats per minute. This is the speed of the song.
- **Bar:** a group of beats. Most songs have 4 beats in each bar.
- **Exclude:** the box in Suno for things that you do not want.
- **Hook:** the part of the song that people remember.
- **Meta tag, or tag:** a direction in [square brackets] on the lyric sheet.
- **Near rhyme:** two words with the same vowel sound but a different end. Example: "beach" and "feet".
- **Run:** one try in Suno.
- **Stanza:** a group of lines with a blank line after it.
- **Style box:** the box in Suno that describes the sound.
- **Syllable:** one beat of a word. "Dancing" has 2 syllables.

---

## 5. Suno rules the kit follows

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

## 6. The other commands in the plugin

- **/sunotoolkit:** opens, updates or resets your kit.
- **Songwriter (suno-songwriter):** ask Claude in any chat to build a style, Exclude list, tags or settings for a song, or to fix a song that went wrong. It follows the same rules as the kit, and only writes lyrics when you ask.
- **Rhyme builder (rhyme-builder):** ask Claude to "build my rhyme dictionary," "rebuild the rhyme list," or "add these words to my rhyme dictionary." It can build any size, and add a list of slang lines like `rizz = his`.

---

## 7. Saving, devices and privacy

- Songs, artist profiles and My words save to **your** Claude account by themselves. They show up on any device where you're signed in.
- **Two devices at once:** if a song was changed in both places, the one you're on wins and the other copy goes under Versions on the Suno tab. Nothing gets thrown out.
- Your kit is **private** to you unless you share it from the page's Share menu.
- Nobody else, including the plugin's creator, can see your songs.
- The chat and the Suggestor run on your normal Claude usage.

---

## 8. When the kit itself has a problem

**The chat or Suggestor says it only works inside Claude.**
Open the kit from claude.ai or the Claude app, not from a downloaded file.

**"Couldn't reach your account. Saved in this browser for now."**
You're signed out, offline, or you said no to the permission prompt. Your work is safe in this browser, and it goes up the next time the kit can reach your account. You can also sign in and press Save.

**Rhymes are thin, or common words are missing.**
You're probably on the 5,000-word starter list. Ask Claude to "build my rhyme dictionary."

**"Couldn't load the word list."**
The dictionary files are missing from your copy. Ask Claude to "build my rhyme dictionary," or run /sunotoolkit and accept the update.

---

## 9. Updating the kit

When a new plugin version comes out:
1. Install the new plugin.
2. Type **/sunotoolkit.** Claude sees your copy is older and offers to update it.
3. Say yes. Your songs, profiles and words are safe, because an update only changes the page, not what you saved.

To start over completely, delete the kit from your artifacts and run /sunotoolkit again. Your songs are stored with that copy, so deleting it can delete them too. Copy anything you want to keep first.

---

## 10. Version history

License: GNU AGPL-3.0. See the LICENSE file.

- **0.53 to 0.63:** see CHANGELOG.md.
- **0.52:** genre, inspiration and 58 feelings that write your style for you.
- **0.51:** six tabs instead of 12, lyrics and tools side by side, a copy button for each Suno box, auto-save, light and dark, Build backwards with plain talk before rhyme, Ideas, section locks, and a songwriter skill that works on its own.
- **0.50:** the Lyric Soul Method (soul interview, show don't name, kill the first draft, genre voice, subtext, soul check), two new Heart of the song boxes, a Soul pass in the Suggestor, no-conflict rules and checks, and a 3:30 length cap in the Feel check.
- **0.40:** updated for Suno v6.1: new model menu (v6.1 first), new Weirdness defaults (30-40% normal, 40-50% fusions), Copy all now follows Suno's page order, and the chat knows the tested pitfalls and the new ending.
- **0.30:** this help guide, version and credit added to the kit, plugin and readme.
- **0.20:** rhyme dictionary built on install and loaded in small pieces, rhymes grouped by syllable count, three-syllable rhymes, My words, the rhyme builder, and the songwriter skill.
- **0.10:** first plugin release of the Suno Song Kit (For 6.0).

---

Suno Song Kit (For 6.1), version 0.63 (beta)
Created by Christopher Rowe, zombieradish@gmail.com

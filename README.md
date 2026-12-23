# Suno Song Kit (PLUGIN FOR CLAUDE AI)

Songwriting tools for Suno v6.1. **(PLUGIN FOR CLAUDE)** Created by Christopher Rowe, zombieradish@gmail.com

Version 0.63 (beta)

## Download

**[Download the Suno Song Kit](https://github.com/MusicalMiestro/Suno-Song-Kit/releases/latest/download/suno-song-kit.plugin)** (always the newest version)

Open the downloaded `suno-song-kit.plugin` file in Claude and press **Install**. Then type `/sunotoolkit`.

## Install in Claude Code

In a Claude Code chat:

```
/plugin marketplace add MusicalMiestro/Suno-Song-Kit
/plugin install suno-song-kit@suno-song-kit-marketplace
```

Or in your terminal:

```
claude plugin marketplace add MusicalMiestro/Suno-Song-Kit
claude plugin install suno-song-kit@suno-song-kit-marketplace
```

Then type `/sunotoolkit`.

## Update to a new version

**If you downloaded the file:** download it again with the link at the top, open it in Claude and press **Install**.

**If you installed it in Claude Code:** run this in your terminal:

```
claude plugin update suno-song-kit@suno-song-kit-marketplace
```

Then start a new chat and type `/sunotoolkit`. Claude offers to update your copy of the kit, and your saved songs stay safe.

Claude won't tell you when there's a new version. To hear about them, press **Watch** at the top of this page, then **Custom**, then **Releases**.

## What's in this repo

- `.claude-plugin/marketplace.json`: the marketplace file Claude Code reads when you add this repo
- `plugins/suno-song-kit/`: the plugin itself (the kit page, the songwriter skill and the rhyme builder)

The plugin's own guide is in [plugins/suno-song-kit/HELP.md](plugins/suno-song-kit/HELP.md).

## License

GNU AGPL-3.0. See [LICENSE](LICENSE). You can use, change and share it, but if you share it or run a changed version for other people, you have to share your code under the same license.

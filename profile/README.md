<p align="center">
  <img src="https://raw.githubusercontent.com/StoneSongInn/.github/main/profile/assets/banner.png" alt="StoneSong Inn: open tools for the gaming table. A lit inn at night under a moon shaped like a twenty-sided die." width="100%">
</p>

**Pull up a chair.** We make free, open source tools for tabletop role-playing games: a character sheet to play with, and a toolkit to build your own.

## 📖 [Tome](https://github.com/StoneSongInn/tome)

**A 5E-compatible character sheet that does the bookkeeping for you, in one HTML file.** No server, no install, no account, and nothing leaves your computer.

<a href="https://github.com/StoneSongInn/tome"><img src="https://raw.githubusercontent.com/StoneSongInn/tome/main/docs/wiki/images/combat.png" alt="Tome's Combat page, showing the turn, active effects, conditions, hit points, armor class and spell slots" width="100%"></a>

Hover or tap any number to see how it was calculated, track a whole fight, level up with a guided wizard, and ask what-ifs in plain words.

**[Download](https://github.com/StoneSongInn/tome/releases/latest)** · **[Getting started](https://github.com/StoneSongInn/tome/wiki/Getting-started)** · **[Guide](https://github.com/StoneSongInn/tome/wiki)**

## 🎲 [stonesong-sdk](https://github.com/StoneSongInn/stonesong-sdk)

**A toolkit for building tabletop tools in Python, Go, and JavaScript.** It covers dice, checks, creatures, and fifth edition rules, with no third-party dependencies. The same seed gives the same roll in every language:

```python
from stonesong_sdk.dice import roll
from stonesong_sdk.rng import Xoshiro128StarStar

roll("4d6kh3", Xoshiro128StarStar(7)).total   # 14, in Go and JavaScript too
```

It's in early development, so APIs may change before 1.0.

**[Getting started](https://github.com/StoneSongInn/stonesong-sdk/wiki/Getting-Started)** · **[Wiki](https://github.com/StoneSongInn/stonesong-sdk/wiki)** · **[Roadmap](https://github.com/StoneSongInn/stonesong-sdk/wiki/Roadmap)**

## 🍺 Join in

Found a bug or have an idea? Open an issue on [Tome](https://github.com/StoneSongInn/tome/issues) or the [SDK](https://github.com/StoneSongInn/stonesong-sdk/issues). To contribute code, start with the contributing guide for [Tome](https://github.com/StoneSongInn/tome/blob/main/CONTRIBUTING.md) or the [SDK](https://github.com/StoneSongInn/stonesong-sdk/blob/main/CONTRIBUTING.md).

---

<sub>Independent projects, not affiliated with or endorsed by any game publisher. Code is MIT licensed; game content keeps its own license. Legal notices: <a href="https://github.com/StoneSongInn/tome/blob/main/LEGAL.md">Tome</a>, <a href="https://github.com/StoneSongInn/stonesong-sdk/blob/main/LEGAL.md">SDK</a>.</sub>

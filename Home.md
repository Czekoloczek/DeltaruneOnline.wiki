**DeltaruneOnline** lets two or three people play DELTARUNE together, each on their own PC. It is built on top of the [Local Multiplayer mod](https://gamebanana.com/mods/601376) by Yomsman: instead of sharing one keyboard, every player runs the full game and the games exchange only the buttons each player presses.

> **Status: early.** Only Chapter 5 works so far. Two people have played it between two PCs over the internet (a Windows host and a Linux client under Proton, about 14 ms ping), through the first battle of the Dark World, without the games drifting apart, and when one player quits, the other game shows it at once. A longer session, a chapter change and three players on separate PCs are not tested yet. Expect rough edges and please [report what you find](Troubleshooting#reporting-a-problem).

## Pages

- [Building the online version](Building-the-online-version): what you need and how to patch your own game files.
- [Playing with a friend](Playing-with-a-friend): hosting, joining, sharing the save, the waiting screen, playing over the internet.
- [Settings](Settings): every option in `dronline.ini`.
- [Troubleshooting](Troubleshooting): error messages, the waiting screen, desyncs, Linux notes and how to report a problem.
- [FAQ](FAQ): input lag, faint hearts, chapters, number of players, Linux, game files.

## What it feels like

- **No input lag, no slowdown.** Each game measures the ping and sends its input just early enough that nobody waits, so the game keeps its full 30 fps.
- **Your own SOUL reacts at once.** In battle your heart is drawn where your keys put it, and bullets hit it where you see it.
- **You always know which heart is yours.** The other players' SOULs are drawn faint on your screen; how faint is [your choice](Settings).
- **Everyone sees the same game.** The games stay identical because they all get the same input; the status line at the top shows the ping and warns if the games ever drift apart.

For how it works inside, see [docs/DESIGN.md](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/DESIGN.md) in the repository.

---

DeltaruneOnline is not affiliated with Toby Fox or the authors of the Local Multiplayer mod. No game or mod files are distributed here: you patch your own copies. This project is made with AI (Claude).

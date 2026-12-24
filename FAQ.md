## Is there input lag?

Not for what you control most directly. Each game measures the ping and picks an input delay so that nobody ever waits: below roughly 30 ms ping there is none, at 80 ms it is 1 or 2 frames. Your own SOUL in battle ignores that delay: it is drawn where your keys put it, and bullets hit it where you see it. The game never slows down to wait for the network.

The other players' hearts lag behind slightly on your screen, so now and then a bullet may seem to pass through another player's heart. Every hit follows what the dodging player saw.

## Why are the other players' hearts so faint?

Several hearts of the same shape in one box are easy to mix up, so your game draws only your own SOUL in full colour and the others at 10 % opacity. It is drawing only: their hearts still move, dodge and get hit on every PC. To change it on your screen, set `other_souls` in `dronline.ini`: `0` hides them, `1` draws them as the game does ([Settings](Settings)).

## Why not rollback, like fighting games?

Rollback needs to save and restore the whole game state every frame. GameMaker gives no way to do that for DELTARUNE, so the project uses input lockstep with an automatic delay instead.

## Which chapters work?

Only Chapter 5 for now. Chapters 1 to 4 are planned ([#21](https://github.com/Czekoloczek/DeltaruneOnline/issues/21)).

## How many players?

Two or three, like the Local Multiplayer mod.

## Do I need the Local Multiplayer mod?

Yes. DeltaruneOnline turns the mod's local multiplayer into online play; it does not replace it.

## Can I play over the internet without opening ports?

Yes, with a virtual LAN such as WireGuard, Tailscale, ZeroTier or Radmin VPN. See [Playing with a friend](Playing-with-a-friend#playing-over-the-internet).

## Does it work on Linux?

Yes, under Proton: one of the two PCs it is tested on runs Linux, the other Windows. Chapter 5's intro video does not show there; the screen stays black for its 30 seconds and then the online game goes on by itself ([Troubleshooting](Troubleshooting#black-screen-at-the-intro-video-linux-proton)).

## Can a program or an AI play?

Yes. With `agent=<port>` in `dronline.ini`, a program on the same PC can read the game state and send input for that PC's player ([Settings](Settings), [docs/agent-api.md](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/agent-api.md)). It reads the overworld, dialogue and menus; of a battle it only sees that one is going on.

## Does this share game or mod files?

No. The repository contains only its own code and the rules for changing your files. Every player patches their own copy of the game and of the mod.

## Can I keep playing offline with the patched game?

Yes. Without `dronline.ini` (or with `mode=off`) it plays exactly like the modded game.

## Is it finished?

No. Two people have played Chapter 5 between two PCs over the internet, through the first battle of the Dark World, without the games drifting apart. A longer session, a chapter change and three players on separate PCs are not tested yet. The plan is on the [project board](https://github.com/users/Czekoloczek/projects/3) and in the [issues](https://github.com/Czekoloczek/DeltaruneOnline/issues).

## Who made it?

The project is made with AI (Claude): code, analysis and documentation.

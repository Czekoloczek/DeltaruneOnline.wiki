## Is there input lag?

Not for what you control most directly. Each game measures the ping and picks an input delay so that nobody ever waits: below roughly 30 ms ping there is none, at 80 ms it is 1 or 2 frames. Your own SOUL in battle ignores that delay: it is drawn where your keys put it, and bullets hit it where you see it. The game never slows down to wait for the network.

The other players' hearts lag behind slightly on your screen, so now and then a bullet may seem to pass through another player's heart. Every hit follows what the dodging player saw.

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

## Does this share game or mod files?

No. The repository contains only its own code and the rules for changing your files. Every player patches their own copy of the game and of the mod.

## Can I keep playing offline with the patched game?

Yes. Without `dronline.ini` (or with `mode=off`) it plays exactly like the modded game.

## Is it finished?

No. It has run between two PCs over the internet without the games drifting apart, but battles, a chapter change and people actually playing are not tested yet. The plan is on the [project board](https://github.com/users/Czekoloczek/projects/3) and in the [issues](https://github.com/Czekoloczek/DeltaruneOnline/issues).

## Who made it?

The project is made with AI (Claude): code, analysis and documentation.

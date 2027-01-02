---
slug: entry-0-new-games-for-old-consoles
title: "Entry 0: new games for old consoles"
authors: [dmitry]
tags: [personal, retro, platforms, cpp]
description: "Where ToyGine2 comes from: a shop, customers asking for something new, and the rules for an engine not yet written."
sidebar_position: 1
image: /img/blog/2026-07-18-0.webp
date: 2026-07-18
---

The lamp is on over the repair bench, and under the counter there is a notebook with a single line in it so far. I fix old consoles and computers and sell them over that same counter. Now I have taken on something I never did in this shop: I am writing an engine so I can make new games for them.

<!-- truncate -->

[In short](#short) · [Asking for new](#requests) · [A motor for toys](#engine) · [Rules](#rules) · [What's next](#next)

## In short {#short}

More people come looking for old hardware every year, and there are hardly any new games for it. I decided to make them myself and started with the engine, the shared base a game is built on for different machines. For now it is mostly decisions on paper and an empty repository.

- Started an order notebook.
- Named the engine ToyGine2.
- Chose a language, C++23.
- Wrote down the rules I don't want to back away from.
- Listed the machines the engine has to build for.

## They ask for new, the shelves hold old {#requests}

The shop is small. In front are the counter and the shelves: consoles, home computers, boxed games, cartridges, cassettes. At the back is the bench where I take apart whatever people bring in.

They bring all sorts. Most often it is a console that spent years in a loft. The owner took it down, plugged it in and got a black screen. The cause is usually dull: oxidised contacts, dried-out capacitors, a cracked solder joint by a connector. I clean, replace, resolder and switch on. When the familiar picture comes up, the person across the counter goes quiet for a minute. That minute is probably why a shop like this is worth keeping.

Sometimes it goes differently. A console arrives after somebody else's repair, with blobs of solder where there should be none and a wire running from who knows where to who knows where. The first evening then goes on working out what the last person meant to do. After that I have to fix it twice: their work first, then the fault. Ever since, I note my own modifications on the job card, so the next repairer, who may well be me, doesn't have to guess.

Years at the bench have shown me these machines from the inside. I've seen how few parts they have and how much was squeezed out of those parts. Memory was counted in kilobytes, and a frame had to be ready for the screen refresh whether the programmer liked it or not. The games people bring in with their consoles were made by people who knew the hardware down to the last register. I respect that, and I admit I have always envied them a little.

There are more customers lately. Grown-ups who had one of these as children. Children who heard about it from their parents. Someone is after the exact box that went missing in a house move. Someone is holding a cartridge for the first time and asks which way round it goes.

And the shelves hold what they always held. The list of games for these machines closed long ago, so whatever came out back then keeps going round. A cartridge gets bought, finished, sometimes brought back, and off it goes to the next person. Enthusiasts do make new games for old hardware, but there aren't many, and few of them reach my counter.

The one who asks most is a boy with a Game Boy. He got it from his parents and has finished everything that came with it. He has nearly finished everything I had, too. He usually looks along the shelf and asks, “Nothing new?” I used to say nobody makes new ones for it. That wasn't quite accurate, but it was close enough for him to sigh and take an old one.

I can't blame the people who stopped releasing games. Production shut down, they moved on to other machines, and that is how things go. But the console didn't break. It switches on, reads a cartridge and waits for buttons just as it did on the first day. A working thing that nothing new ever happens to looks a bit odd on a shelf.

One day I got tired of my own answer. I took a clean notebook from under the counter, wrote “Orders” on it and put down the first line: a new game for the boy. I didn't set a date. He asked if it would be soon. I said no, and this time I was entirely accurate.

Then I sat over that line for a long while. Repairing a console and writing a game for it are different trades. A repairer knows how a signal gets from the connector to the processor, where to look for a break and what heats up when it shouldn't. That isn't enough to invent a level, draw a hero and make him jump so that you want to jump again. I will have to learn all of it. But I decided to start where my hands already feel surer: with the mechanism under the game.

The shop is called Toyman Interactive. Everyone sees the sign over the door; I will write the name in this journal once and call it “the shop” from here on.

![A boy holding a handheld console waits at the counter while the shopkeeper writes in an open notebook](/img/blog/2026-07-18-1.webp)

## A motor for toys {#engine}

My customers have been saying since childhood that they want to play with a little toy on the console, and they mean a game. I picked the habit up behind the counter. That is where the shop got its name, and the engine too: toy plus engine, a motor for toys. It came out as ToyGine2.

So why a motor at all, if the order is for a game? You can write a game straight for one machine: talk to its video memory, read its buttons, count time by its timer. That is how it was done then, and good things still come out that way. But I have more than one console on my shelf, and customers turn up with different ones. If I wrote every game afresh for every machine, the order notebook would run out before the first order was filled.

The engine takes that difference on itself. The game says: draw this, read the buttons, tell me how much time has passed. The bottom layer knows how that is done on a particular machine, and each platform has its own. Everything above is shared.

It is much how I keep my tools. One soldering iron, one pair of tweezers and one multimeter serve every job, while adapters and schematics belong to each console. The more that can go into the shared part, the less work each new machine brings. The boundary has to be honest, though. Pretend two different things are the same and it will come out at the worst possible spot.

```mermaid
flowchart TD
    G["Game"] --> E["ToyGine2: shared code"]
    E --> D["Desktop systems"]
    E --> M["Home consoles"]
    E --> H["Handhelds"]
```

It looks simple on the diagram. In practice these machines have little in common. Some have files and threads, others only a cartridge and memory addresses. Some do fractional arithmetic in hardware, on others you fake it with integers. There may be one screen or two. The shared layer has to keep these quirks from leaking into the game uninvited, and no machine should pay for comforts it can't afford.

Good engines already exist. Most of them, though, expect hardware that counts memory in gigabytes. A console from my shelf is the wrong size for one: the engine alone needs more than the whole machine has. There are tools for particular old machines too, but they usually know one platform and don't intend to learn others. I need a base that carries a desktop computer and a handheld with the same game code.

There is a second reason, which I may as well state now. I want to for my own sake. I like to understand how a thing works, and the bench taught me long ago how to get there: take it apart and put it together. Building an engine from the first part up is a long road to one game for one boy. I know that and I'm taking it anyway. Meanwhile I have suggested he try something from the bottom shelf.

For whoever writes a game on this engine one day, the promise is this: you write it once. Building for another console should change settings and leave the story, the levels and the hero's behaviour alone. The first game will show how far that holds. Somewhere there is bound to be an exception, since the same picture reads differently on a big screen and a tiny one.

I also settled one thing in advance. The engine is there for the games. You can fiddle with a foundation forever, because something can always be rewritten more prettily. So the order notebook will stay where I see it every time I bend down for solder. If a new piece of the engine brings no game closer, it can wait.

![One circuit board on the repair bench, wired to two different consoles](/img/blog/2026-07-18-2.webp)

## Rules before the first line {#rules}

Before writing any code I wrote down what it should be like. Repairing other people's work, you quickly see the difference between a board that was designed and a board that had things added as they came up. The second one gives itself away by its jumper wires.

I chose C++23, with bits of C17 where needed. It may seem a strange choice for machines decades older than the standard. But the standard lives in the compiler on my desk, and what reaches the console is machine instructions. A modern language lets me compute and check a lot at build time, before the game has gone anywhere.

Then the rules themselves.

**No hidden heap memory.** The heap is where a program asks for memory while running. On a big machine you needn't think about it. On a console memory runs out fast, and after a long session it can fragment until there seems to be enough free but no single piece large enough. So by default the engine takes only what was declared in advance. It is like the sprites-per-line limit on an 8-bit console: the ceiling is known before launch, and you can plan around it.

**No exceptions or RTTI by default.** Exceptions are the C++ mechanism that, on an error, carries execution somewhere up the call chain. RTTI stores type information in the program so it can be queried at run time. Both take space and are not always predictable in timing. A function will return its error openly, as a code or as `std::expected`, a type holding either the result or the reason it failed.

```cpp
// A sketch of how a call that can fail should look.
const auto sprite = loadSprite(id);
if (!sprite) {
  return std::unexpected(sprite.error());
}
```

It is a little longer to write. In return the code shows where something can go wrong, and that spot is hard to skim past.

**Determinism.** The same button presses should give the same result. Then a bug can be reproduced on demand. In repair work the nastiest fault is the one that only shows up on Tuesdays, and it is no nicer in a program.

**Zero-cost abstractions.** A convenient name or type shouldn't cost more cycles or bytes than what I would write by hand. I'll have to measure that, because promises like this are only kept by eye in articles.

**Composition over inheritance, and attention to data.** An object is assembled from parts and does without a long family tree. Data that gets processed together sits together, so the processor doesn't chase it all over memory.

All these rules come to one thing: stay close to the hardware and don't hide the price of a decision from myself. The price is convenience. Much of what an ordinary program takes ready-made from the standard library I will have to write myself, or check that it doesn't drag the heap in. I expect to be cross with these rules now and then. That is why they are written down early: after a hard day, giving in always looks reasonable.

I want tests to enforce the rules, since memory can't be trusted with it. Where I promise no heap, a test should confirm it. Where I promise speed, there should be a measurement, on a console or at least an emulator as well as on a desktop. I will write down decisions and why I made them, because in six months I won't remember. A repairer has job cards for this; a programmer has notes and commit history.

Now the shelf. The engine has to build for these machines:

| Family          | Platforms                                          |
| --------------- | -------------------------------------------------- |
| Desktop systems | Windows, Linux, macOS                              |
| Home consoles   | Sega Mega Drive, Nintendo 64, GameCube, Wii, Wii U |
| Handhelds       | Game Boy Advance, DS, 3DS                          |
| Hybrid          | Switch                                             |

Twelve names are easy to write down in an evening. Each one means its own compiler, its own libraries and its own way of running a program and seeing that it is alive. For the consoles I am counting on communities that have already cleared the road: ClownMDSDK for the Mega Drive, devkitPro for Nintendo's machines, libdragon for the Nintendo 64. Without them the list would stay a daydream.

The desktop systems aren't there for show. They are comfortable to debug on and quick to run tests on. But a desktop forgives a lot that a console won't, so I can't forget the shelf for a single week.

The original Game Boy, the one the boy carries, isn't on the list yet. The closest handheld I can promise him is the Game Boy Advance. He and I will have to talk about that.

![A twelve-slot cartridge organiser is full, with a thirteenth cartridge lying beside it](/img/blog/2026-07-18-3.webp)

## What's next {#next}

I'll start at the very bottom, with what everything else will rest on. First, checks that stop the program at the point of an error before it spreads. Then strings, because without a heap they need their own solution. Then time and a message log, so that a console can tell me at least something about itself.

Graphics, sound and controls, everything a player sees and hears, come later. Starting with them is tempting, since a picture on the screen is far more cheering than a line in a test report. With nothing solid underneath, though, it would all need redoing on the second console. That will be harder to explain to the boy than to myself.

Alongside this I need builds and tests that run by themselves on GitHub. I won't check twelve machines by hand after every change; I know myself.

There is no game in these plans yet. There is a line in the notebook, and it isn't going anywhere.

---
title: "Small Games, Big Shift: Rethinking Education After Building Games With My Nephews and AI"
description: "What do kids actually need to learn in the age of AI?"
pubDate: 2026-11-27
status: "Flop"
locale: "en"
tags:
  - AI
  - Education
seriesId: future-education
series: Education
seriesOrder: 1
translationKey: studio/ai-games-future-education
cover: ../_assets/ai-games-future-education/cover.jpg
coverAlt: "On deep matte charcoal textured paper, a warm-ivory silhouette of a child walks steadily along stepping stones while a larger, faceless muted-teal silhouette kneels ahead, placing the next ochre-edged stone into the dark"
draft: false
---

Over two afternoons this year, I sat down with my two nephews—ages nine and seven—and built two multiplayer games together, one with ChatGPT and the other with Gemini (playable collection: [Ethvan's Game](https://zenxhunger.github.io/ethvans-game/)). The whole experience felt like a small window onto a massive shift—and onto a new set of questions landing on every family's doorstep.

It started earlier this year when I began using AI on side projects outside of work: first this personal site (`zenxhunger`), then a personal finance dashboard, a Texas Hold'em hand-review tool, and a semi-automated content workflow. I went from trying Claude Code in the CLI, to watching every lab ship desktop agent harnesses, to realizing each model had its own strengths and subscribing to Grok, ChatGPT, Gemini, and Claude alike. Late in the year, riding Google's wave of model releases, I settled into Antigravity with Neon as my daily driver. Along the way I genuinely fell in love with building again (turning that joy into productivity and income is still a work in progress), and somewhere along the line my three-nights-a-week poker habit quietly turned into learning and creating with AI. Honestly, it is a much better pastime.

![2026 GitHub contributions graph showing 2,403 contributions in the last year](../_assets/ai-games-future-education/github-contributions-2026.png "My GitHub contributions over the past year: trading three nights a week of poker for learning and building with AI|full|natural")

## Round One: September, Bringing *Among Us* Into the Living Room

When I visited my sister's place in September, I brought my desktop machine along as usual. My two nephews wandered over to watch, and I casually asked if they wanted to build a game together. They lit up immediately and asked if we could make *Among Us*. Sure, why not. GPT-6 had just launched, I had just paid for a ChatGPT subscription, and this felt like the perfect way to put it through its paces.

My older nephew already knew how to type. I set up a project folder and nudged him to write his idea straight into the prompt box. This was our very first prompt:

> "Build a game: There is an imposter and everyone else needs to do their task and find out who the imposter is before the imposter kills everyone. Everyone else beside the imposter are called crewmates. There is a button and when someone presses the button, everyone gathers around the button to discuss who they think is the imposter. Also, when someone is killed, and someone finds their body, they report it and everyone gathers around the button to discuss. There are tasks everyone beside the imposter does. Their are two ways the imposter loses, one of them is if they find out who the imposter is. Another way is everyone finishes their tasks before the imposter kills everyone. Can you support multiplayer mode where players sharing the same monitor and keyboard?"

Aside from that last sentence—which I reminded him to add because we only had one keyboard and mouse—he defined every single rule himself. It genuinely surprised me: at nine years old, he already had a clear grasp of role concepts (*crewmates* vs. *imposter*), game flow, and win/loss conditions. I am not sure I could have articulated a system that cleanly at age nine. Part of it may be what people call "English-language thinking," or training in structured expression—something worth digging into later.

Codex was still fairly slow back then. Between runs, I prompted them to flesh out more details, like fog of war and kill cooldowns. A few minutes later, a playable web game actually appeared on screen. An idea turning into an interactive artifact in minutes—you could practically feel the rush of positive feedback in the room. Once they started playing, real issues surfaced immediately: key conflicts on a shared keyboard, sluggish movement—so we iterated round after round.

As the game took shape, we wanted their parents to join in too. To keep the momentum alive while Codex was slow, I stepped in as ghostwriter to push it from a single-keyboard prototype into a networked multiplayer game—adding an 11-room maze, three special roles, and a 30-second voting timer. That evening, our whole family spread out into different corners of the house, joined the same room, ran tasks while watching our backs for the imposter—chasing, fleeing, and laughing across the rooms.

![In-game screenshot of Orbit, our September Among Us-style multiplayer game](../_assets/ai-games-future-education/orbit-gameplay.png "Our September game, Orbit: built in one afternoon from a single-keyboard prototype into a multi-device networked maze|full|natural")

## Round Two: Thanksgiving, *Foodland* Growing Out of Hand-Drawn Comics

Before I visited again for Thanksgiving, the boys asked ahead of time if Uncle could bring the "game-making gear" again. There was something charming about it: in their mental model, the intelligence that helped build games still lived inside that metal box I carried over.

This time, my older nephew handed me a few sheets of paper—his own hand-drawn comic panels about a planet where healthy food and junk food go to war. It was a natural fit for a game. I assigned roles on the spot: the older brother would be PM, owning the story and gameplay design; the seven-year-old would be QA, playtesting and hunting for bugs. They looked back at me: "Then what do *you* do?" I paused for a second before their dad chimed in: "Uncle is the Tech Lead." I laughed. Fair enough.

This time we switched our coding setup from Codex to Antigravity with Neon. My older nephew already knew the drill. I snapped photos of his drawings and dropped them into the folder, and he typed the opening prompt himself:

> "Mr.Gemini. we are going to make a game called: Junk Food VS Healthy Stuff. Our game takes place in a planet called Foodland. The player gets to decide to be on the Junk Food side or the Healthy side. There is going to be a cutscene and is like this: If they pick the Healthy side, we will provide details later in what the characters and scenery looks like. We have provided character illustrations in the photos."

Once he set the premise, I suggested saving the finer details for later turns—ideas flow much faster once you can see the first playable screen. Neon was fast and steady; within a handful of turns, we had a game supporting a single-player story, two-player co-op, and two-player versus. I promoted them on the spot to PM Lead and QA Lead. Every time I called the younger one "QA Lead" after that, he dissolved into giggles.

The next day they kept iterating. Whenever they ran out of ideas, they didn't even wait for me—they just asked Gemini for suggestions, adding a character closet, a coin economy, an upgrade shop, and cross-device accounts. When coins proved too easy to earn, my older nephew asked to lower the win rewards; when AI drifted toward clichés, he shut it down cleanly (`"no carrot mech or soda mech"`). Even funnier was the subtle shift in his tone toward AI: polite `"Mr. Gemini"` on day one became an impatient `"please fix that right now"` on day two. Half laughing, I reminded him: "Our engineering team has a headcount of one."

Before I left, I told them that if they wanted to keep developing the game, they would need their own GitHub accounts. Both kids accepted the concept without blinking—which is how the open-source repository linked at the end of this post came to be, with both of them listed as official collaborators.

![In-game screenshot of Foodland (Junk Food VS Healthy Stuff)](../_assets/ai-games-future-education/foodland-gameplay.png "Foodland (Junk Food VS Healthy Stuff), born from hand-drawn comic panels over Thanksgiving: two days to a three-day story, multiplayer, shop, and cross-device accounts|full|natural")

## Looking Ahead at Education Through These Two Afternoons

### 1. Simply "Wanting" Something Is Becoming the Most Valuable Trait

The strongest impression these two afternoons left on me is this: **"wanting" used to sound like mere desire, but in the future it may be the bedrock of personal growth.**

Wanting to understand how something works, wanting to build a game world, wanting to pull off something you're proud of. In the past, even if a kid dreamed of making a game, years of dry syntax, tooling, and engineering hurdles stood between *wanting to build* and *actually playing it with family*. Most sparks went out long before the first taste of positive feedback. It reminds me of so many kids in the past who didn't lack curiosity—they were just unlucky enough never to meet the teacher who could light that fuse. Now most of that wall has collapsed: if you genuinely want something, AI can help you find a path toward it. The real danger ahead isn't lack of access—it's wanting nothing at all, having nothing that lights you up.

### 2. Defining the Problem Precisely: From "Answering Questions" to "Articulating a World"

Breaking a fuzzy intuition into clear rules, edge cases, and acceptance criteria is becoming a new form of basic literacy. As AI deepens its understanding of the world, it will get far better at handling vague inputs—yet what it fills in automatically will always be humanity's most common, middle-of-the-road default. You may carry mountains and oceans in your head, but if you cannot define them, you are reduced to piling on negative constraints—*not like this, remove that*—inching toward your vision by trial and error, far slower than simply describing the world you want clearly upfront.

One concrete observation on how this skill grows: works with rich, self-consistent world-building like *Pokémon* are quietly priceless. My nephews' grasp of concepts and mechanics is closely tied to their love of Pokémon—a universe packed with new entities (Charmander, Ivysaur, Blastoise) and interlocking rules (evolution conditions, type matchups). Once a kid can accurately explain how Pokémon works to a friend, explaining their own game rules to an AI comes almost naturally.

### 3. Upended Learning Paths—and How Worldviews Take Shape

Traditional learning is strictly sequential: first computer fundamentals, programming languages, and networking; only then do you build your first real app. Today, it isn't that those fundamentals no longer matter—it's that the sequence has been turned upside down. You build the product first; when it hits a wall, you loop back to learn the underlying principles so you can fix it alongside AI.

There is also a deeper timing gap. My generation didn't get single-person AI leverage until midlife; the next generation is getting it twenty years earlier. What does that twenty-year head start actually do? There is a fundamental difference in state: adults already built their foundational knowledge frameworks and worldviews before AI arrived, so we mostly use AI to create; children are using AI to build their knowledge frameworks and worldviews themselves.

### 4. Long-Feedback Muscles and the Quality of Craft

When AI compresses creative feedback down to a few minutes, does it carry the same risk as short-form video? Will kids fail to build the "long-feedback muscle" needed to tolerate boredom and push through plateaus? Constantly creating and shipping new features feels great, but that rush is shallow. Once you put a creation in front of real users, long feedback loops return; and what separates a fun little toy from a truly well-crafted work is precisely that slower, sometimes tedious stretch of refinement.

This points to a very concrete role for parents in the AI era: rather than standing on the sidelines endlessly praising "great job," become your child's first serious user—encourage them while giving small, honest user feedback, help them stick with refining *one* creation rather than starting a new project every day, and work with them to turn a 60-point prototype into an 85-point piece of work.

### 5. The Quiet Unease Behind Zero Handwritten Code: What Actually Stays?

My nephews built a ten-thousand-line multiplayer game without writing a single line of code. The experience was clearly meaningful—yet beyond the fun and the pride, what did they actually internalize? Perhaps the answer loops back to the first point: their "wanting" was protected. Because it stayed alive, they will want to build more; along the way they will hit walls and learn how to solve real problems—and *that* process will inevitably become part of who they are.

Seeing my two nephews carry whole worlds in their heads and hand them over to AI smoothly, without friction, made me genuinely happy. This, I suppose, is what being truly AI Native looks like. Consider this post the *Flop*—the opening chapter—of a series on education, capturing both the excitement and the open questions from watching the next generation work alongside AI up close. From what makes a good school in the age of AI to how kids grow inside real feedback loops, I plan to keep watching and keep writing.

---

## Source Code & Playable Collection

- Playable collection: [Ethvan's Game (Orbit + Foodland)](https://zenxhunger.github.io/ethvans-game/)
- Open-source repository: [zenxhunger/ethvans-game](https://github.com/zenxhunger/ethvans-game) (both nephews are official collaborators)

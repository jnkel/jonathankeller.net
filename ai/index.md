# AI and Retro Gaming

**November 27, 2026**

*TL;DR: [Please Use AI](https://shawnsmucker.substack.com/p/please-use-ai) (if you want to suck all the fun out of a fun hobby and make retro gaming communities a worse place for everyone).*

## Disclaimers

**Everything in this post is my own personal opinion**, and mine alone. It does not represent the opinions of my employer, of communities I participate in or moderate, of people I talked to while writing this, or of anyone else but me.

**It is also not a response to any particular project, person, or incident.** The ideas and sentiments expressed here are conclusions I have come to over a period of several months of observing, thinking, and discussing with dozens of people. If you feel like I'm talking about your project personally, I promise I'm not.

**This is a contentious topic**, and one I am emotionally invested in. I understand people will have significant differences of opinions. I'm hoping we can talk about it instead of shouting over each other, and it's OK if we don't agree.

**I'm not here to talk about how useful AI is or isn't**, because this changes rapidly and is highly variable depending on what you're working on.

**I'm not here to talk about broader ethical issues surrounding AI or the technology industry.** These are important topics, but many words have been said about them. I don't have much to add, besides my own perspective on one little microcosm of the computing world.

**The retro gaming scene is very diverse**, with many different subcommunities, most of which I have little to no familiarity with. My perspective is on the people, consoles, and games I personally interact with. If you're part of a different retro gaming community, I'd love to hear your perspective.

The reasons I'm writing this post are:

- To help me develop and flesh out my own opinions.
- To start conversations. If you have some insight I haven't considered, I want to hear about it!
- To get others thinking about how to responsibly integrate AI into our society.
- To be able to share my thoughts with people in one place rather than having half-baked fragments of this conversation a hundred times.

## Who?

Hi, I'm Jonathan. I go by NobodyNada in gaming spaces. For my day job, I work on low-level firmware for a microcontroller vendor.

The moment that defined my career was when I was 12, and YouTube recommended me [this video](https://www.youtube.com/watch?v=xI3xZAn7r2A) of an emulator playing Nintendo Entertainment System games and visualizing the memory accesses. I thought it was cool, and wanted to see if I could download the visualizer and try running it on more games.

The author published their source code, but I couldn't get it to run on my machine, and I didn't understand what was going on well enough to fix it.  But the emulator itself was less than a thousand lines of code, so I thought maybe I could write my own? The project was way over my head, but it just barely looked *doable*.

That project took all my afternoons and weekends for the next several years. Eventually I got the emulator to work, and by that time I didn't care anymore about my original goal of visualizing memory access patterns. I was hooked in the process of working on that emulator, and was more interested in learning to emulate more games and improving accuracy and performance. I spent hours getting my CPU to pass all the community's test ROMs, days debugging screen corruption in Mega Man 2 (it was because my emulation of a branch opcode took one cycle too long), and weeks implementing a "checkpoint" system for cycle-accurate emulation of interactions between various chips in the system without losing performance to frequent context-switches between them.

Eventually I moved on from the project to other things, and I'm not sure if I even have the source code anymore. At the end of the day it was just another crappy unremarkable emulator, with no value except sentimental. But the things I learned working on that changed my life. I got my first internship at Intel because I knew how a memory bus works; I got into grad school because I knew how to write bare-metal code; and I was able to learn nearly anything I needed to about how modern computers work because it was just one or two new concepts on top of my thorough foundational understanding of a 40-year-old computer.

Then in ~2021, I got involved with the Super Metroid speedrunning community, where I spend lots of time studying and reverse-engineering the game, with the goal of understanding it better; helping speedrunners discover new strategies; and writing tooling to help us learn more or get better at the game. This was my first time actively contributing to a retro gaming community rather than just passively lurking and working on my own projects; and through it I've made many incredible friendships:

![A few of the friends I've made!](bttb.jpg)

Some of my most interesting work within the Super Metroid community has been:
- Developing the current fastest known way to beat the game; involving a race condition into a buffer overflow into a null pointer dereference into an integer overflow into a bad computed jump into execution from unmapped memory into analog interactions with the DMA hardware into arbitrary code execution ([writeup](https://tasvideos.org/8214S)/[talk](https://www.youtube.com/watch?v=Bb87PVxjQis))
- [Saving several seconds on the Mother Brain fight](https://www.youtube.com/watch?v=7SHD9L_Jx5Q) in 100% by writing [a program](https://github.com/jnkel/mbsim) to search for the optimal way to manipulate MB's neck movement 
- Contributing [features useful for speedrunners](https://github.com/MiSTer-devel/SNES_MiSTer/pull/462) to the MiSTer FPGA emulation project

I use AI in my day job. I try to be pragmatic about it; sometimes it saves time and sometimes it doesn't. Sometimes it helps design something useful or saves on tedious rote work; sometimes it wastes my time with unusable slop. Sometimes it's the best tool for the job, and sometimes it's not. I have some reservations about the technology, but it's part of the job I've been hired to do.

And in my spare time, I keep working with Super Metroid, hanging out with my friends on Twitch and Discord and keeping my skills sharp by digging into some new project or mystery involving the game.

## Why?

Why do we spend all this time trying to learn more and get better at a 30-year-old game? What value does this bring to our lives, or to society? What goal are we trying to accomplish, and what would we be doing instead if we reached the goal? Or, as YouTube commenters love to say towards anyone who spends their time on passion projects, "why didn't you spend your time trying to cure cancer instead of wasting it on these silly games?"

The answer, of course, is that *knowing* more and *being* better is not the point. The value is in the process of *learning* and *getting* better. I get to practice skills that directly make me better at my job, while having fun hanging out and working together with my friends: sharing in the successes and frustrations, building upon the work of others and leaving things for others to build upon, and forming human connections that last long beyond the point any of us actually cared about the game itself anymore.

This is not always obvious to outsiders of the community. If there's some new strategy, technology, or tool that could help us beat the game faster, why wouldn't we wholeheartedly embrace it? But we're not here to beat the game faster; we're here to *have fun*, and if something isn't fun, we won't use it. For example, the any% category on our leaderboards is fairly heavily curated in terms of what glitches and tricks are allowed. There's an unrestricted category with a significantly faster world record that uses memory corruption glitches to skip large portions of the game; and it's celebrated as a brilliant technical achievement, but most people don't run the unrestricted category because it's not as *fun*.

This came into clarity for me when reflecting on an incident that took place some time before I joined the community. There was a prolific contributor who was *extremely* knowledgeable about the game, but also incredibly hostile and abrasive. He held his knowledge over others' heads, discrediting their achievements as inferior to his own, discouraging their attempts to learn, constantly starting fights and driving many good people out of the community. Yet he was allowed to remain in the community for many years, because everyone thought we needed his expertise.

Eventually, the community came to the realization that it's just a video game and we don't *need* anything. Allowing someone to constantly make us miserable in the name of progress is counterproductive to our goal of having fun and building a community, and so we should make decisions (like kicking out this member) that better the community even if they impede progress.

## Enter AI

So...AI. AI is a means to an end: you give it a goal, and it will relentlessly attempt to accomplish that goal.

This is rather at odds with the idea of a hobby project, where *the goal isn't the point*. The "goal" is just an arbitrary objective to give us something to strive for; the *actual* goal is the striving itself. We're not looking for means to an end; we're looking for ends for our means. So, an ends-machine such as AI is rather antithetical to our purpose, and thus, most people I come across in retro gaming communities prefer not to use it.

This should be rather obvious if you look at our relationship with software development. Most of the world has long moved on from the days of writing code in assembly, counting cycles and bytes to make your program fit and doing hours of meticulous work just to implement something simple. Yet, we still do this. We could make a game a lot faster if we used Unity or Godot or Unreal Engine or whatever, but making a game as fast as possible is not the point.

I've met roughly two kinds of programmers in retro gaming communities:

- Those who came from a non-technical background and want to write code as a hobby, but have no interest in the high complexity and fast pace of modern software development. They want a system where they can read the entire documentation in a weekend, and then spend years learning to build things with it. (I've met people who are *fantastic* assembly coders, but have never written a single line of code in a higher-level language).
- Those who are software developers professionally, but for their hobby projects, they want a break from the high complexity and fast pace of modern software development. They want to do highly constrained work where the whole computer system can fit in their head and they have to spend hours focusing on the details, moving each byte through the CPU by hand, instead of always thinking in high-level architecture and frameworks.

(I fall into the second category.)

The common thread here is forgoing modern tools and conveniences to do things by hand. Therefore, it should come as no surprise that we're not very interested in a shiny new tool that lets you avoid doing things by hand.

This is a situation that developed somewhat naturally due to the difficulty of working with retro gaming systems. Modern compilers don't work very well with obsolete systems, due to a general lack of tooling as well as many architectural quirks that make code generation impossible or inefficient. There is no economic value in this work, and there are much easier ways to accomplish things like making a game, so retro gaming attracted the kind of people who were in it specifically for the challenge. Combine that with a constant stream of nostalgia-driven enthusiasts who hang around to mooch off the output of the community, and the occasional YouTuber to make videos showing off the work being done for a wider audience, and you had a fairly healthy ecosystem.

But now that the effort barrier has been suddenly removed, things are starting to get weird. All of a sudden, there's a bunch of newcomers to our communities, showing up with entirely AI-written ports, decompilations, tools, games and patches, etc. that they had Claude throw together in a day. They demand that we adapt our communities around their workflows and projects, they have little understanding of their own creations and answer technical questions with walls of unreadable AI-generated prose, they treat our hobbies as some miserable tedious chore that they've majestically arrived to save us from, and they react with rudeness and hostility whenever anyone is less-than-excited about this, calling us dinosaurs who are doomed to go extinct and get replaced.

And most of the time, these are entirely new people to the community who aren't likely to stick around for more than a couple weeks because they don't have that desire to learn, invest time, and build friendships that is driving the rest of us.

## So what happens next?

Let's suppose that we take the AI-boosters' advice, abandon our old workflows, and have AI generate content to our hearts' content.

At first, we'll see an explosion in new ports, games, ROMhacks, tools, and knowledge as all of the tedium and toil has been automated away. Imagination will be the only limit. The enthusiasts will love this, more content than they've ever seen before! And if you want to get into the hobby, you can just ask all your questions to ChatGPT -- no need to interact with people who might take a while to respond or snap back at you when you treat them poorly.

But we'll have turned a community-driven creative hobby into a consumeristic pay-to-play. We're optimizing for people who want to play a game for an afternoon or work on a project for a weekend, at the expense of those who want to devote years to a craft. And so, in a few years, those who formed the core of the community -- those who were here for the long term rather than short-term fun -- will be forced to find something else to do with their time, some other place that still welcomes long-term hobbyists. The old community will become a revolving door of short-term projects, and eventually just silos of people paying Sam and Dario for entertainment rather than an authentic community space.

I don't think this is a positive outcome for anybody. I don't have anything against people who are just looking for a bit of consumerist entertainment, but we should let them do it on their own, or in "communities" of other like-minded people. Those of us who are here for long-term projects and relaxing, fun hobbies with friends should keep this distinction in mind and, if we value the survival of our communities, make it clear that AI-driven projects don't belong in our spaces.

And anyone who is interested in working on AI projects: by all means, go do what you enjoy; but don't be surprised when communities built on doing things the old-fashioned way are less-than-welcoming about it, as you have committed the equivalent of bringing AI-generated images to an artist community or AI-generated music to a community of musicians.

## Is some AI use okay?

I don't think it's all black-and-white. There's a wide spectrum between absolutely no AI use and a community full of vibecoders, and the dividing line is somewhere in the middle. At the same time, I can't think of a use for AI that doesn't have some sort of caveat:

- AI is a useful learning/research assistant, even if it's not doing work for you
    - ...but communities are full of people who love to talk about ideas and answer questions, and replacing that with AI pushes you into a silo
- Experienced software developers might want to use AI for things they aren't going to learn from
    - ...but saying some people are allowed to use AI and others aren't is a weird double standard, and only widens the gap between experienced programmers and newbies
- AI can be used for automating tedious parts of a project
    - ...but this whole post is about one person's chore might be another person's hobby, and using AI might deprive you of an opportunity to collaborate on a project and make a new friend
- AI might be the only way some project gets done
    - ...but this is a video game, no project *needs* to get done
- AI can be used to write tools adjacent to a project, rather than automating the project itself
    - ...but working on that tool could have itself been an interesting project that would benefit the whole community

I'm not really advocating for "blanket bans" on AI. I think communities and individuals have some leeway to decide for themselves where exactly the line is. But I think we need to consider that nearly *any* use of AI brings some level of harm through a missed opportunity to learn and collaborate, and we need to seriously ask ourselves whether those costs are worth it and aligned with our goals as a community.

As for me personally, I have chosen to entirely forgo the use of AI when working on projects related to retro games. There's growing concern of how developers will learn new things and stay sharp as AI does more and more of the actual coding work, and so, while I use AI for my job, doing my off-the-clock projects by hand is an easy way to ensure my coding skills don't atrophy.

## Aren't you just projecting your values onto others?

I mean, kind of? The whole point of values is that they're the things that matter to me and that I think are right. I can't control you, and I get that you might come to a different conclusion because you have different values than me. That's fine, that's part of being human. But I also get to disagree with you and try to persuade you, which is what I'm doing here.

In particular, I know there are many who don't agree with me that the community matters more than the game. They're just here for the games and don't care about the people (beyond whatever the community can do to enable them to play games). In some sense, we all started from this point; but if you can't at least respect that there *is* a community larger than just the game, we probably won't find much common ground. If this describes you, I suggest you go find communities full of people who think like you, rather than trying to force your way into communities that think like me. (Though I have doubts about the long-term prospects of communities built of people who don't care about communities.)

## Conclusion

A lot has changed in the software world over the past few years. In many ways, it feels like the invention of the automobile: getting from point A to point B is much faster and more individual than ever before, and adapting to this new technology requires paving over what used to be -- at great costs to the natural environment and to the society we've built within it.

But as we urbanized, we recognized that people still like spending time outside, and so we established national parks. During the week, sure, go sit in traffic on the freeway on your way to optimize shareholder value; but on the weekend, take a break from it all by hiking and camping in the wilderness, without listening to people complaining about how much faster it would be to get to the other end of the hiking trail if only they bulldozed it and built a freeway (just think about how many more people would see the pretty waterfall if they didn't even have to get out of their car!)

In the same way, sure, go ahead and adapt to the ways AI is changing society, but let's at least recognize that some of us like to take a break from it in their time off. Let's set this hobby aside as a national park for people who like to enjoy the wonder and beauty of computing instead of trying to get it over with as fast as possible.

---

Why doesn't your AI go cure cancer instead? Let us keep our silly games.

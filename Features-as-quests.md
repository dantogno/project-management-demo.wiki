Contributed by [Victor Chelaru](https://github.com/vchelaru)

## Features as Quests

I'll start with an experience many of us have had as gamers - we play a game and think, "This really sucks. Why didn't they do X instead". The problem and solution seem evident. It's part of a professionally-made product, and it survived months or years of development - how could the pros let this happen? Two facts help explain why games ship with obvious design problems:

* Design problems stand out more on finished products rather than ideas. The more playable a game is, the more obvious design problems seem.
* Game designs harden over time. Late changes require overhauling existing systems, making some prohibitively expensive.

These two realizations motivate us to prioritize certain aspects of the game development process over others. The first is to make the game playable as soon as possible, and to prioritize features which make the game seem "more complete" as far as playability goes. For example, elements which would be considered polish should be postponed as long as possible unless polish ties in to systems which are also necessary for game play (such as an animation system).

I've found that even when designing games in even the most familiar and simplest of genres, the early product can surprise me and inspire new ideas. By contrast, games such as [Fusion Sentient](https://www.microsoft.com/en-us/p/fusion-sentient/9wzdncrfhwd3?activetab=pivot:overviewtab) were not playable until over six months of development mainly due to technical reasons. Once the team was able to play the game it became clear that we needed to change the design; however, by that point many of our systems had grown deep roots.

Practically speaking, new feature development should begin with the game in a playable state. I think of this as a safe place - like a town where I might talk to an NPC to see available quests. I pick a feature (quest) and brave out into the dangerous wilderness. As a feature is added the game may be broken, temporarily, but development should prioritize bringing the game back to a playable state soon to evaluate the newly-added feature in context of the entire game as a playable unit. If the game sits in an unplayable state this is a reason for worry - the team may be spending a long time developing a feature without checking if if it makes design sense. Just as a quest requires completing the task and also returning to the town to collect the reward, a feature requires finishing the specific task and also making sure the game is playable as a game. It isn't enough to make sure the game compiles!

## The Beginner Knows What is Wrong, the Expert Knows How to Fix It

The phrase "The beginner knows what is wrong, the expert knows how to fix it" provides a template for how to interact with individuals who have vastly different context on a problem. The beginner is someone who is sensitive to a problem but may not know how to fix it. This may be a person taking a car to a mechanic, a patient explaining symptoms to a doctor, or a gamer experiencing frustration in a game. The beginner doesn't have the context to know how to solve the problem but they are intimately aware of the problem.

The expert is someone who spends enough time in a particular domain to understand the way individual parts interconnect and how one change may impact adjacent systems. The expert usually does not understand the problem that the beginner is experiencing, and usually does not share the same perspective as the beginner.

This beginner/expert relationship is common in game development and software development, and it explains games require playtesting (player is the beginner, designer is the expert) and testing (tester is the beginner, programmer is the expert). However, the beginner and expert metaphor also covers the experience of a single developer over time. When designing games "on paper", the designer plays the role of an expert. The designer may understand how various parts of the design interconnect and consequences of a change - at least in theory. However, it is very difficult for a designer in the "expert" role to simultaneously play the role of a beginner.

As a game takes shape, the designer is able to play the game "as a beginner". If a designer can temporarily forget the reason for the current state of the game, then the designer can play the role of beginner more effectively, and problems will be easier to identify.

## Plan vs. React

If a project suffers, a planner's explanation may be "we didn't plan ahead". But if a team accepts the limits of planning, then the reason may change to "we weren't prepared to react". A game team can prepare to react by:

* Make the game playable early, and keep it playable throughout development
* Perform playtests continually, both internally and externally
* Avoid systems which may grow deep roots, making late changes more difficult
* Accept features being only 80% complete. This keeps development speed high, and allows feature evaluation early. Polish can come at the end.
* Prove design ideas, don't speculate
* Expose variables to easily tune all aspects of the game so iteration remains quick

Given the limits of planning, especially when it comes to *finding the fun*, I think we will be best served by maximizing our ability to react early and quickly.
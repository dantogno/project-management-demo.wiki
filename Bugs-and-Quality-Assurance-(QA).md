# Bugs

**Bugs** are defects in the project, as opposed to issues describing new features or other tasks.

Unfortunately, every project has bugs and the larger and more complex a project becomes, the more bugs that will inevitably surface. Every time the project is changed, there is a chance that a bug is introduced. You can't 100% prevent this no matter how careful you are.

In the heat of development, changes are made at a high clip. Any of these changes can introduce a new bug or reintroduce an old one. As a result, it makes sense to ignore many bugs until later in a release cycle when fewer changes are happening. 

Some bugs are more important to fix and can't be ignored. As a result, when logging bugs developers might categorize their severity. Bugs that block development or block player progression are important to prioritize. There are two types of progression stopping bugs. **Hard locks** are full on crashes where the game stops running. **Soft locks** are scenarios where the game is technically still running but there is no way for the player to continue playing. For example, falling out of the world with no way to respawn would be a soft lock.

Some bugs affect the clarity or usability of gameplay features and should also be addressed in order to more accurately evaluate features. Polish issues that don't affect the core gameplay are lower priority. Even retail games that have passed thorough QA processes will inevitably ship with a number of lower severity bugs. 

# Quality Assurance

Due to the problems with clones and shovelware that caused the [video game crash in the early 80s](https://en.wikipedia.org/wiki/Video_game_crash_of_1983), many game storefronts, especially for consoles, have tight quality standards. Games must be certified by the storefront's official Quality Assurance (QA) group. Any time a change is made to a project, it must be resubmitted for approval. In order to deter developers from relying on a storefront's QA as their primary testers, it is common to offer only a limited number of free submissions, after which each new submission incurs a fee. This encourages developers to formally test their games in an internal QA process before submitting them for release. Since any change can introduce an issue, a project must be internally re-tested after every change before submitting to QA. As a result, it is common to completely lock down a project from new changes other than approved bug fixes that have been thoroughly tested. This is why it is risky for students to wait to the last minute to integrate work before a release, as it does not leave time for thorough testing.

![Nintendo seal of quality](https://images.nintendolife.com/441bb1ef35c52/gallery-24273-245-304007.original.jpg)

# Logging bugs

Bugs should be logged in an issue tracker (like on GitHub!). Most importantly, you must describe the issue clearly and briefly. Bugs should follow a specific structure, documented below. Every studio or publisher may use a slightly different structure. It's important to follow the structure closely to make issues easier to process for producers and developers.

Here is an example: https://github.com/dantogno/project-management-demo/issues/6

- **Severity -** Use [labels](https://docs.github.com/en/github/managing-your-work-on-github/managing-labels#:~:text=1%20On%20GitHub,%20navigate%20to%20the%20main%20page,name%20to%20associate%20it%20with%20the%20selected%20items) to categorize the severity of bugs and what release they were found in. I recommend color coordinating the bug labels so that all bugs share a color.
   - **A:** highest priority progression stoppers
   - **B:** a defect that negatively affects most players a great deal.

- **Release -** Use labels that correspond to the release the bug was found in. Again, I recommend color coordinating the release labels so that all release labels share a color and all releases share a color.

- **Title -** Describe the part of the game that the bug happens in and a brief description of it in the issue title.

- **Steps to reproduce -** ("repro steps") If I can't reproduce the problem, I can't fix it! Include essential relevant info such as what branch, what scene to play, and what the player must do to observe the problem. Be sure to consider things like starting from the title screen or any other step that may be required to reproduce the issue.

- **Results -**  If I follow these repro steps, this is what I will observe (the incorrect behavior).

- **Expected results -** Explain the correct behavior that should occur if I follow the repro steps and the game is working properly.
   - Avoid telling developers how to fix the game! Just describe the problem and what you think is supposed to happen instead, **from a player's perspective.** Avoid tech jargon.

## Screenshot or it didn't happen

If there is _any_ ambiguity about how to reproduce the bug, include a screenshot or video. This is essential, a picture is worth a thousand words.



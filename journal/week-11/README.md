# Week 11 — Moving toward user testing

**Jeboy Compuesto · CART 470 · December 2, 2026**  
**Project: Concordia Soundscape Explorer**

[Back to journal](../../README.md)

This week, my focus was on moving our accessibility goals toward user feedback. After our recent campus recordings and photography, I wanted to understand whether the prototype was ready for people to try. On November 29, I asked the team about testing readiness and offered to help adjust the experience where needed. On November 30, I followed up because I felt that gathering feedback could help us identify what to improve.

I also contacted Florian directly to ask how we should approach testing with blind and low-vision participants. I asked what a useful session would look like, which interactions we should focus on, and whether the prototype needed adaptations before inviting anyone. Florian suggested sharing a working URL with a potential user and arranging a recorded Zoom session to gather their comments and observations. This gave me a more concrete direction for testing, although no session has taken place yet.

The team's response highlighted a tension between wanting feedback early and having a stable enough experience to test. André explained that development was still ongoing and that the platform was not yet ready for screen-reader use. That distinction matters: someone being able to open the website does not necessarily mean they can navigate its locations, understand its controls, and explore a soundscape independently.

The project has continued progressing technically. André merged updates to the map and Python functionality and backed up the MongoDB information in JSON. Daniel updated the tutorial carousel's images and descriptions, and his branch was merged on December 1. The current code also includes a location list with keyboard navigation and an Enter-key action to open the selected location. These are useful foundations, but they still need to be evaluated as part of the complete experience.

Our Figma Browse and Explore concepts provide a reference for that experience: choose a campus location, open its panorama, and access the listening controls and scene information. For my design work, the important question is how clearly the implemented interface communicates each step. I want feedback to help us identify confusing transitions and instructions, rather than assuming that the intended flow is obvious.

Deployment remains a practical blocker. André reported that the repository's large image files were preventing deployment, and the team discussed moving the photographs to AWS so the application could reference hosted URLs. Without a shareable version, the remote testing Florian suggested is difficult to organize.

My main takeaway is that accessibility depends on coordination between design, implementation, and testing. My next priority is to help establish a manageable testing flow once the prototype is accessible through a working link. I would focus on choosing a location, entering the soundscape, understanding playback, and returning to browsing. Completing the About page and clarifying instructions are also useful ways I could support the platform while deployment is being resolved.

## References and process context

- [Team Discord discussion](https://discord.com/channels/1549780587210866739/1549780589316669522) — November 25–December 2 project updates and my November 29–30 testing discussion.
- [Client Discord discussion](https://discord.com/channels/1553439929055322262/1553439929789579367) — my November 30 questions and Florian's testing suggestions.
- [Figma Browse and Explore concepts](https://www.figma.com/design/Q7NrYsexZH61uEJ1RqhCsj/Concordia-Soundscape-Explorer?node-id=130-23).
- [Shared project repository](https://github.com/dreneder/Concordia-Soundscape-Explorer) — current implementation and merged updates.
- [Fizzy project board](https://app.fizzy.do/6280766/boards/03gvoc2wc6a4pdofowds0gh1t) — existing project records.

Team workspace links may require access.

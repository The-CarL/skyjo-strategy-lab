# Why Skyjo Strategy Lab uses AWS

Skyjo’s online table needs a server to manage the parts of play that are hidden from the browser. Lambda runs the game engine, validates the human player’s moves and plays the bots’ turns. DynamoDB stores the current match and completed game history, so players can use their private recovery key to resume a match in another browser.

AWS keeps the game service, storage and public site together. CloudFront caches public assets and forwards game requests without caching to the IAM-protected Lambda origin. Both the site and API use `skyjo.carloperottino.com`. The physical-table coach at `/coach` runs in the browser and saves its board on that device, just like the downloadable coach.

Skyjo releases package the browser assets and Lambda handler together from a clean, committed checkout. AWS meters service usage. The hosting guide covers the release steps and estimated costs, and the traffic controls cover limits and incident response. [Hosting guide](../infra/README.md) · [Traffic controls](../infra/traffic.md)

Flip 7 Lab runs its simulations and tabletop coach in the browser and ships its models and research results with the site. Vercel provides static hosting and builds from its GitHub repository. [Flip 7 engineering notes](https://github.com/The-CarL/flip7-strategy-lab/blob/main/ENGINEERING.md)

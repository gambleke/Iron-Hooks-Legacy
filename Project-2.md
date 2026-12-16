# Iron Hooks Legacy
TECH 3650 · Project 2 · Integrated Roblox Game Experience

[Play the published experience](https://www.roblox.com/games/107531069483859/Iron-Hooks-Legacy)

## Revised project brief

The player starts on a ship and has to reach the pirate treasure. Coins give players a reason to explore before they finish. The core loop is to spot a pickup, choose a route around a hazard, collect the reward and check the counter before moving on. Reaching the chest is the goal. The coin count measures how much the player collected along the way.

**Must have.** A working spawn, a navigable route, reliable coin tracking and a reachable treasure chest.

**Should have.** A short opening prompt, a visible coin total and sound feedback on pickup.

**Nice to have.** Optional routes through the fleet and a personal best for repeat runs.

## How one pickup becomes ten coins

CoinPickupScript runs on the server. When a character touches a coin, the script checks for a living Humanoid and resolves the character to a player. A per-coin flag blocks repeated touches while the pickup is unavailable. The script calls PlayerDataManager.AddCoins with a reward of 10 and sets a 15-second respawn interval. The server controls the award so a client cannot simply request a larger amount. The player sees the running total in the Pirate Treasure display.

## Interface and feedback

The opening Pirate Escape panel explains the objective before the first jump. Its yellow Set Sail button stands out against the brown panel. The top-right counter leaves the center clear for judging jumps. The pickup sound gives immediate feedback while the player is watching the next landing. OnePieceUI creates temporary dark banners with gold borders on the client so messages are easy to distinguish from the scenery.

## Revision reflection

The biggest issue appeared when the public game opened on a blank baseplate. Studio showed the ship and islands, but someone following the game link could not reach them. I prioritized the launch problem because it blocked every other feature. With ChatGPT's help, I checked the public place and published the cloud version of Iron Hooks Legacy from Studio. A later Roblox Player session showed the Set Sail panel, ship deck and treasure island. That confirmed players could start on the intended map. With more time, I would add a clearer landmark at the first turn and test whether new players could find the route without help.

## Verification and AI support

I used ChatGPT for scripting support, troubleshooting, screenshot selection and drafting this explanation. When I asked why the map was missing, it compared the live spawn with Studio and helped republish the correct place. I checked the result in Player and kept the version with boats and water. I rejected the older Unit 4 map for the final gallery. The coin values and player checks were verified against the Studio script. A successful spawn does not establish that every obstacle, sound or multiplayer interaction works.

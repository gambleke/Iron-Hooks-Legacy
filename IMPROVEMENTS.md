# Improvements and testing

## Changes in the current build

| Problem | Change | Evidence |
| --- | --- | --- |
| The public place opened on a gray baseplate. | Published the cloud map with ships and water. | Roblox Player later showed the ship and treasure island. |
| A player needs a clear first action. | The opening panel explains the goal and offers Set Sail. | The Player capture shows the instructions and button. |
| Multiple body parts can touch one coin. | The server checks the character and locks each pickup before crediting the player. | CoinPickupScript shows the guard before AddCoins. |

## Next improvements

1. **Asset reliability.** Review the five asset warnings from Studio. Check each affected object in Player and replace any missing or inaccessible asset. Retest the pickup sound.
2. **Multiplayer rewards.** Have two players touch the same coin together. Confirm one award, independent balances and a collectible coin after respawn.
3. **Navigation.** Put a visible marker at the first turn. Ask two new players to find the walkway without hints and record where they hesitate.
4. **Replay value.** Add an optional personal best for the fastest completed route. Keep the main treasure objective visible on every run.

These are proposed checks and changes. The multiplayer test and classmate feedback still need documented results.

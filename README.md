# HoloPrint Fixer for Geyser

A Minecraft Bedrock resource pack that fixes compatibility issues between [HoloPrint](https://holoprint-mc.github.io) and Geyser servers using `GeyserIntegratedPack`.

## The Problem
When playing on a Java-Bedrock crossplay server, many servers use the `GeyserIntegratedPack` to fix visual parity issues. However, this pack modifies `armor_stand` entities and `player` render controllers, which completely breaks HoloPrint's holograms and its in-game controls (stick, leather, amethyst shard).

## The Solution
This Fixer pack is a stripped-down version of the `GeyserIntegratedPack`. It shares the same UUID as the server's pack, tricking your Bedrock client into loading this local pack instead of the server's version. We have removed the conflicting armor stand and player render controller files, allowing HoloPrint to function normally while still keeping most of Geyser's other visual fixes intact.

## Download
You can download the latest `.mcpack` file here:
[Download HoloPrint-Fixer-for-Geyser.mcpack v1.1.3](https://github.com/sagarchaulagai/Holoprint-Fixer-For-Geyser/releases/download/v1.1.3/HoloPrint-Fixer-for-Geyser.mcpack)

## Installation & Usage
1. Download the `.mcpack` file from the link above.
2. Double-click the file to import it into Minecraft Bedrock.
3. Go to **Settings -> Global Resources**.
4. Apply both the `HoloPrint Fixer for Geyser` pack and your specific `HoloPrint` hologram pack.
5. Join your Geyser server and enjoy your holograms with fully working controls!

## Credits
Based on the GeyserIntegratedPack by the GeyserMC team.
Modified to support HoloPrint by [sagarchaulagai](https://github.com/sagarchaulagai).

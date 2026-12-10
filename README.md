# Skyfall

Skyfall is a Minecraft 1.21.1 NeoForge mod focused on Elytra and mace PvP boss fights.

## The Interceptor

A persistent aerial boss pursues and circles a nearby non-creative player. Before attacking, it marks a predicted impact point with a bright particle ring and a warning sound. It then dives using vanilla mob attack damage. After a hit, timeout, or collision, it climbs and moves laterally to a point above local terrain before resuming pursuit.

Spawn it in a world with:

    /summon skyfall:interceptor

The first pass uses vanilla zombie, Elytra, and mace visuals. Its gear cannot be looted. Incoming player damage follows vanilla rules, including player mace attacks.

Create, Create Aeronautics, and Terralith are not required dependencies. The encounter uses vanilla movement, heightmaps, particles, sounds, and damage sources.

## The Chainwarden

A ground-focused fighter that closes with axe melee attacks and occasionally fires an arrow when it cannot reach its target. If a player is high above it and still ascending, it winds up with a particle warning before throwing a chain tether. While tethered, the player is reeled toward the Chainwarden and upward movement is checked. Hit the visible chain with an axe to break it; the tether has a short duration and a cooldown.

Spawn it in a world with:

    /summon skyfall:chainwarden

For a quick tether test, fly or jump high enough to be above the Chainwarden while moving upward. When the warning particles appear, move your crosshair onto the chain and hit it with an axe.

## Development

Use JDK 21 and Gradle. Run gradle build to compile and gradle runClient to launch a test client.

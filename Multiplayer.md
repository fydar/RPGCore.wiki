RPGCore plans to support multiplayer with it's server-only SDK and Unity-free content delivery system.

## Content Management

RPGCore.Packages exposes functionality for building game data that's usable by both the server and the client.

## Supporting Network Architectures

Gameplay can be made multiplayer with many different architectures. This means that there won't be a once-size-fits all solution to making games multiplayer.

### Fully-Authoritative Servers

Fully-Authoritative behaviours can be achieved by having some nodes that act as inputs from the client. These node can then fire behaviours on the server.

For an example of this, think about the `ActivatableNode` that recieves input from the client and then consumes the item on the server. The consumption of the item is processed by the server.

All of the effects of client events inside the server simulation (such as stat increases or taking damage) should propegate to the clients.

### Deterministic Lockstep Simulation

The mathmatics behind RPGCore can be modified to occompany deterministic simulation.

The node-based architecture is unlikely to be able to be rewindable for deterministic simulations that require resimulation.

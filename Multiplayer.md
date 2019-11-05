RPGCore plans to support multiplayer with it's server-only SDK and Unity-free content delivery system.

Gameplay can be made multiplayer with many different architectures. This means that there won't be a once-size-fits all solution to making games multiplayer.

## Content Management

RPGCore.Packages exposes functionality for building game data that's usable by both the server and the client.

## Fully-Authoritative Servers

Fully-authoritative behaviours can be achieved by having some nodes that act as inputs from the client. These node can then fire behaviours on the server.

For an example of fully-authoritative behaviours, think about the `ActivatableNode` that receives input from the client and then consumes the item on the server.

![View Network Architecture](img/view-network-architecture.png)

### The Game-Logic View

This layer of the network architecture is where all fo the gameplay logic happens. This runs on the server, but the client can use the same game-logic to perform client-side prediction and to understand the changes to the view.

### The View Dispatcher

The View Dispatcher determines what sub-set of the Game-Logic View that one (or more) players can see.

- In a game of perfect knowledge, there can be a single View Dispatcher for multiple players
- In a game of imperfect knowledge shared team-wide, there can be a single View Dispatcher for a team of players.
- In a game of imperfect knowledge, there must be a single View Dispatcher for every player.

The View Dispatcher modifies a view that can be efficiently synced across the network.

### The Network Batcher

This layer simply listens to changes that occur in the View Dispatcher's view, batches them and then sends them across the network. Similar to the View Dispatcher, this can be shared across multiple characters.

### The View Mirror

Consumes the RPC's emitted from the View Dispatcher in-order to replicate the view View Dispatchers view.

## Deterministic Lockstep Simulation

The mathematics behind RPGCore can be modified to accompany deterministic simulation.

The node-based architecture is unlikely to be able to be rewindable for deterministic simulations that require re-simulation.

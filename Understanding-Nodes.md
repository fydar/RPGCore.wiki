A "node" is composed of a template and an in object that is instantiated per usage of this node. I'm going to refer to these as the template and the instance.

The node template has input and output "sockets" that define how nodes connect to eachother. These sockets have a corresponding object on the node instance that is hard-typed.

## AddNode Example

Below is an example of an incredibly simple node. This node simply adds two floats together and outputs the result. Note the distinctive sections marked with comments.

```csharp
// Node Template Definition
public class AddNode : Node<AddNode, AddNode.AddInstance>
{
    // Node Sockets
    public InputSocket ValueA;
    public InputSocket ValueB;

    public OutputSocket Output;

    // Socket to Connector Mapping
    public override InputMap[] Inputs (IGraphConnections graph, Metadata instance) => new[]
    {
        graph.Connect(ref ValueA, ref instance.ValueA),
        graph.Connect(ref ValueB, ref instance.ValueB)
    };

    public override OutputMap[] Outputs (IGraphConnections graph, Metadata instance) => new[]
    {
        graph.Connect(ref Output, ref instance.Output)
    };

    // Boilerplate Create Method
    public override AddInstance Create () => new AddInstance ();

    // Node Instance Definition
    public class AddInstance : Instance
    {
        // Node Instance Connectors
        public Input<float> ValueA;
        public Input<float> ValueB;

        public Output<float> Output;

        // Node Logic
        public override void Setup (IGraphInstance graph, Actor target)
        {
            // Subscribe to events, setup variables...
        }

        public override void OnInputChanged ()
        {
            // Fires when an input value changes.
            Output.Value = ValueA.Value + ValueB.Value;
        }

        public override void Remove ()
        {
            // Unsubscribe from events, dispose members...
        }
    }
}
```

## Serialization and Deserialization

### Node Template's

Node templates are serialized and delivered to the game client to control behaviours within the game.

```json
{
  "0x472c7ba2": {
    "Type": "RPGCore.Behaviour.RollNode",
    "Data": {
      "MinValue": 15,
      "MaxValue": 25,
      "TooltipFormat": "{0}"
    },
    "Editor": {
      "Position": {
        "x": -117,
        "y": -141
      }
    }
  }
}
```

### Node Instance's

Node Instances are serialized to store game state for save files.

```json
{
  "0x472c7ba2": {
    "Seed": 55469312,
    "Output": {
      "Connection": {
        "Value": 19,
        "ConnectionType": "System.Int32, System.Private.CoreLib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
        "ConnectionId": 0
      }
    }
  }
}
```

## Performance

Creating and setting up a node at runtime doesn't perform any reflection. This is thanks to the "Socket to Connector Mapping" section; however allocations are made to allocate the result of it's evaluation. With .Net Standard 2.1 these can become `stackalloc`'s and return `IReadOnlySpan<InputMap>`'s instead
 This will reduce allocations made when instantiating a node.

Minimal allocations are made when creating node connections. A connection is represented by a single object which the `Input<T>` structs wrap.

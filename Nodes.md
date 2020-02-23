A node is composed of a template and an object that is instantiated per usage of the node. I'm going to refer to these as the node template and the node instance.

The node template has input and output "sockets" that define how nodes connect to eachother. These sockets have a corresponding object on the node instance that is hard-typed.

## AddNode Example

Below is an example of an incredibly simple node. This node simply adds two floats together and outputs the result. Note the distinctive sections marked with comments.

```csharp
// Node Template Definition
public class AddNode : Node<AddNode>
{
    // Node Sockets
    public InputSocket ValueA;
    public InputSocket ValueB;

    public OutputSocket Output;

    // Boilerplate Create Method
    public override INodeInstance Create() => new AddInstance();

    // Node Instance Definition
    public class AddInstance : Instance
    {
        // Node Instance Connectors
        public Input<float> ValueA;
        public Input<float> ValueB;

        public Output<float> Output;

        // Socket to Connector Mapping
        public override InputMap[] Inputs(ConnectionMapper connections) => new[]
        {
            connections.Connect(ref Node.ValueA, ref ValueA),
            connections.Connect(ref Node.ValueB, ref ValueB)
        };

        public override OutputMap[] Outputs(ConnectionMapper connections) => new[]
        {
            connections.Connect(ref Node.Output, ref Output)
        };

        // Node Logic
        public override void Setup()
        {
            // Subscribe to events, setup variables...
        }

        public override void OnInputChanged()
        {
            // Fires when an input value changes.
            Output.Value = ValueA.Value + ValueB.Value;
        }

        public override void Remove()
        {
            // Unsubscribe from events, dispose members...
        }
    }
}
```

## Serialization and Deserialization

Both the node templates and the instanced versions of the templates are serializable. RPGCore uses [Json.NET](https://github.com/JamesNK/Newtonsoft.Json) for serialization.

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
        "ConnectionType": "System.Int32",
        "ConnectionId": 0
      }
    }
  }
}
```

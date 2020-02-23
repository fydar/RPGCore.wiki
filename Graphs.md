A graph is composed of a template and an object that is instantiated per usage of the graph. I'm going to refer to these as the graph template and the graph instance.

The graph template is comprised of a collection of node templates.

## Serialization and Deserialization

Both the graph templates and the instances are serializable. RPGCore uses [Json.NET](https://github.com/JamesNK/Newtonsoft.Json) for serialization.

### GraphTemplates

```json
{
  "Name": "Adding Graph",
  "Description": "A graph that rolls 2 values and adds them together.",
  "Nodes": {
    "0a084c2c": {
      "Type": "RPGCore.Behaviour.RollNode",
      "Data": {
        "MinValue": 1,
        "MaxValue": 5,
        "TooltipFormat": "{0}"
      },
      "Editor": {
        "Position": {
          "x": -117,
          "y": 45
        }
      }
    },
    "472c7ba2": {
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
    },
    "0a4f194f": {
      "Type": "RPGCore.Behaviour.AddNode",
      "Data": {
        "ValueB": "0a084c2c.Output",
        "ValueA": "472c7ba2.Output"
      },
      "Editor": {
        "Position": {
          "x": 185,
          "y": -16
        }
      }
    }
  }
}
```

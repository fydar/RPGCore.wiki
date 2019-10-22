In RPGCore, `.bhvr` represent the serialized `GraphTemplate`s that describe behaviours. `.bhvr` files are Json serialized and can be deserialized and editing using RPGCore's editor interface.

Below is an example of the content of a `.bhvr` file.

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

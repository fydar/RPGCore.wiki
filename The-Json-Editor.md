The Json Editor is a flexible solution for creating UI that edits Json files.

## Json Editor Manifests

The Json Editor requires a manifest to be supplied. This provides information about all types that the Json Editor supports.

The manifest being seperate to the code definition allows for the Json Editor to operate without a dependancy on the desired type.

Below is an example of a manifest file that could be provided to the Json Editor.

```json
{
  "Types": {
    "JsonTypes": {
      "Boolean": {
        "Fields": null,
        "DefaultValue": false
      },
      "String": {
        "Fields": null,
        "DefaultValue": null
      },
      "Int32": {
        "Fields": null,
        "DefaultValue": 0
      }
    },
    "ObjectTypes": {
      "SerializedGraph": {
        "Description": null,
        "ImplicitConversions": {},
        "Fields": {
          "Nodes": {
            "Description": null,
            "Type": "Dictionary<LocalId, SerializedNode>",
            "DefaultValue": null,
            "Attributes": [],
            "Format": 2,
            "ValueFormat": {
              "Description": null,
              "Type": "SerializedNode",
              "DefaultValue": null,
              "Attributes": null,
              "Format": 1,
              "ValueFormat": null
            }
          }
        },
        "DefaultValue": {
          "Nodes": null
        }
      }
    }
  },
  "Nodes": {
    "Name": null,
    "Version": null,
    "Nodes": {
      "RPGCore.Behaviour.AddNode": {
        "Inputs": {
          "ValueA": {
            "Description": null,
            "Type": "Single"
          },
          "ValueB": {
            "Description": null,
            "Type": "Single"
          }
        },
        "Outputs": {
          "Output": {
            "Description": null,
            "Type": "Single"
          }
        },
        "Description": null,
        "ImplicitConversions": null,
        "Fields": {
          "ValueA": {
            "Description": null,
            "Type": "InputSocket",
            "DefaultValue": null,
            "Attributes": [],
            "Format": 0,
            "ValueFormat": null
          },
          "ValueB": {
            "Description": null,
            "Type": "InputSocket",
            "DefaultValue": null,
            "Attributes": [],
            "Format": 0,
            "ValueFormat": null
          }
        },
        "DefaultValue": null
      }
    }
  }
}
```

## Json Editor Preview

The Json Editor is currently undergoing development and lacks many usability features from the RPGCore Prototype are still to-be-implemented.

```json
{
  "Name": "Fireball",
  "Description": "Fires a ball of fire that explodes on impact.",
  "Nodes": {
    "0a084c2c": {
      "Type": "RPGCore.Behaviour.RollNode",
      "Data": {
        "MinValue": 1,
        "MaxValue": 5,
        "TooltipFormat": "{0}",
        "Data": {
          "Hi": 0,
          "Goodbyte": false
        },
        "Elements": [
          10,
          15
        ]
      },
      "Editor": {
        "Position": {
          "x": -116,
          "y": 45
        }
      }
    },
    ".....": { },
    "0a4f194f": {
      "Type": "RPGCore.Behaviour.AddNode",
      "Data": {
        "ValueB": "472c7ba2.Output",
        "ValueA": null
      },
      "Editor": {
        "Position": {
          "x": 184,
          "y": -70
        }
      }
    }
  }
}
```

The supplied configuration and sample data produced the below, work-in-progress UI.

![Json Editor Preview](img/json-editor-preview.png)

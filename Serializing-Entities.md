Almost every entity in Basalt can be serialized, with a few exceptions like CameraController in Basalt.Raylib.
The engine uses Newtonsoft.Json to serialize every entity to a json format and, due to how components have to be loaded with their parent entity referenced, it serializes and deserializes them manually one at a time (See ``Entity.SerializeToJson()`` and ``Entity.DeserializeFromJson()``)

### Serializing and Deserializing Entities

```csharp
var json = myEntity.SerializeToJson();
File.WriteAllText("./resources/myEntity.json", json );

var jsonRead = File.ReadAllText("./resources/myEntity.json");
var resultEntity = Entity.DeserializeFromJson(jsonRead);

Engine.CreateEntity(resultEntity);
```

`PushType` is being set when specifying the Push action. It drives what is meant to happen depending on whether a Revit element correspondent to the pushed BHoM object already exists in the model.

Revit element is being considered correspondent to a BHoM object when the latter's `CustomData` contains a value under `Revit_elementId` key and this value is an integer equal to the ElementId of the former. The `CustomData` can be set manually, but usually it will come from previous Pull action (ElementId of pulled Revit element is set to the converted BHoM object's `CustomData`, creating a link between the two).

Currently following `PushTypes` are provided by the [Adapter](https://github.com/BHoM/documentation/wiki/Adapter-Actions#push), with following actions being taken for each:

| `PushType`      | Revit element exists     | Revit element does not exist     |
|----------------|:--------------:|:--------------:|
| `CreateOnly` | do nothing | create new element  |
| `UpdateOnly` | update existing element | do nothing |
| `DeleteThenCreate` | delete existing element and create new one | create new element |
| `CreateNonExisting` | not implemented | not implemented |
| `FullPush` | not implemented | not implemented  |

Default `PushType` for Revit Adapter is `PushType.DeleteThenCreate`.
You can create Hazard Data within data pack JSON files and display them to players through a variety of methods.

## JSON Data

### Location

Hazard Data object must be placed in the `hazard_data` folder of the data pack; that is, `root/data/namespace/hazard_data/...`.

### Format

#### Quadrants

The four Hazard quadrants are outlined in the `diamond` object. Each quadrant's key **must** be its lowercase name, but the quadrant's value can be either the numeral (from **0** to **4**) or its own lowercase name.

Additionally, quadrant keys may be excluded from the `diamond` object to denote that a diamond should use its lowest value; for normal quadrants, this value is **0**, but in the case of the Specific Hazard, it means a blank value. The `diamond` key can also be left out entirely from the JSON object to signify that all quadrants should use their lowest value.

| Quadrant Name   | Quadrant ID  | Values                                                                                                                 |
|-----------------|--------------|------------------------------------------------------------------------------------------------------------------------|
| Fire Hazard     | `fire`       | **0**: `nonflammable`<br>**1**: `above_93c`<br>**2**: `below_93c`<br>**3**: `below_37c`<br>**4**: `below_25c`                |
| Health Hazard   | `health`     | **0**: `normal`<br>**1**: `minor`<br>**2**: `hazardous`<br>**3**: `extreme`<br>**4**: `deadly`                              |
| Reactivity      | `reactivity` | **0**: `stable`<br>**1**: `sensitive`<br>**2**: `violent`<br>**3**: `may_detonate`<br>**4**: `readily_detonates`       |
| Specific Hazard | `specific`   | **0**: `none`<br>**1**: `reacts_with_water`<br>**2**: `oxidizer`<br>**3**: `simple_asphyxiant`<br>**4**: `radioactive` |

#### Pictograms

The `pictograms` array is a simple set of all GHS pictogram IDs to be toggled on in the final screen. A duplicate pictogram ID does not affect the result. Leaving the `pictograms` key out denotes that none of the pictograms should be toggled on.

| Pictogram Name       | Pictogram ID           |
|----------------------|------------------------|
| Explosive            | `explosive`            |
| Flammable            | `flammable`            |
| Oxidizing            | `oxidizing`            |
| Compressed Gas       | `compressed_gas`       |
| Corrosive            | `corrosive`            |
| Toxic                | `toxic`                |
| Harmful              | `harmful`              |
| Health Hazard        | `health_hazard`        |
| Environmental Hazard | `environmental_hazard` |

### Example

Below is an example of the Hazard Data for [Isopropyl Alcohol](https://en.wikipedia.org/wiki/Isopropyl_alcohol) which can be found in the example data pack:
```json
{
  "diamond": {
    "fire": 3,
    "health": 1,
    "reactivity": 0,
    "specific": "none"
  },
  "pictograms": [
    "harmful",
    "flammable"
  ]
}
```

## Using JSON Hazard Data

### Commands

The `hdiamond` command can display Hazard Data loaded through data packs to players.<br>
The syntax for the command is as follows:
- `/hdiamond <targets> id <hazard data id>`

**Example**: `/hdiamond @p id hdiamond:isopropyl_alcohol`

### Hazard Diamond API

You can check if some Hazard Data was loaded through a data pack with `HazardDiamondAPI#hasData(Identifier)` and then retrieve it with `HazardDiamondAPI#getData(Identifier)`. 

> **Warning**: Attempting to retrieve with an invalid `Identifier` will throw an `IllegalStateException`.

#### Example

```java
var id = new Identifier("hdiamond", "isopropyl_alcohol");
if (HazardDiamondAPI.hasData(id)) {
    HazardData data = HazardDataAPI.getData(id);
    // ...
}
```
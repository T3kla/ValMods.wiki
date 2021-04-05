# Areas
The document **areas.json** stablishes this zones. Their properties are retrieved via the field **cfg_id**.

# Example:
```json
{
    "area_0": {
        "id": "area_0",
        "cfg_id": "cfg_0",
        "layer": 1,
        "display_name": "Isle of Not Death",
        "inner_radious": 0,
        "outter_radious": 300,
        "centre": {
            "x": 0,
            "z": 0
        }
    },
    "area_1": {
        "id": "area_1",
        "cfg_id": "cfg_1",
        "layer": 2,
        "display_name": "Isle of Death",
        "inner_radious": 300,
        "outter_radious": 20000,
        "centre": {
            "x": 0,
            "z": 0
        }
    }
}
```

## Flags
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`string` | **id** | The id of the area. |
`string` | **cfg_id** | This id corresponds to the config you want to stablish in this area. |
`int` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,100]
`string` | **display_name** | Name that will appear on screen when player moves between areas. |
`int` | **inner_radius** | Inner radios of the area. | [0,outter_radius)
`int` | **outter_radius** | Outter radios of the area. | (inner_radius,∞]
`Vector2` | **centre** | Centre point of the area. | [∞,∞]
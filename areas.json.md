Example:
```
{
    "area_0": {
        "id": "area_0",
        "cfg_id": "cfg_1",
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
        "cfg_id": "cfg_2",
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
`string` | **id** | Set are id. This id is what **Areas** will search to find their **AreaConfig**. |
`int` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,100]
`string` | **display_name** | Name that will appear on screen when player moves between areas. |
`int` | **inner_radius** | Inner radios of the area. | [0,outter_radius)
`int` | **outter_radius** | Outter radios of the area. | (inner_radius,∞]
`Vector2` | **centre** | Centre point of the area. | [∞,∞]
## Example:
```yaml
area_0:
    name: "Ring 1"
    cfg: "cfg_0"
    layer: 1
    centre: { x: 0, z: 0 }
    radious: { x: 0, z: 600 }

area_1:
    name: "Ring 2"
    cfg: "cfg_1"
    layer: 2
    centre: { x: 0, z: 0 }
    radious: { x: 600, z: 20000 }
```

## Flags
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`string` | **id** | The id of the area. |
`string` | **cfg** | The id of the config you want to stablish in this area. |
`int` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,100]
`string` | **display_name** | Name that will appear on screen when player moves between areas. |
`int` | **inner_radius** | Inner radios of the area. | [0,outter_radius)
`int` | **outter_radius** | Outter radios of the area. | (inner_radius,∞]
`Vector2` | **centre** | Centre point of the area. | [∞,∞]
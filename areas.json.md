## Example:
```yaml
area_0:
    name: "Ring 1"
    cfg: "ring_1_cfg"
    layer: 1
    passthrough: true
    centre: [0, 0]
    radius: [0, 600]

area_1:
    name: "Ring 2"
    cfg: "ring_2_cfg"
    layer: 2
    passthrough: true
    centre: [0, 0]
    radius: [600, 20000]

```

## Flags
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`string` | **name** | The id of the area. |
`string` | **cfg** | The id of the config you want to stablish in this area. |
`int` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,100]
`int` | **radious** | x = inner radius, z = outer radius | 
`Vector2` | **centre** | Centre point of the area. | [∞,∞]
# Model calmtealrover:palletizer-102:palletizer

Packs boxes from the pick-station onto the pallet with a simulated arm and vacuum gripper.

## Configuration

```json
{"columns": 2, "rows": 2, "layers": 2, "box_height_mm": 100}
```

| Attribute | Type | Required | Description |
|---|---|---|---|
| columns | int | yes | boxes along the pallet x-axis, 1 or more |
| rows | int | yes | boxes along the pallet y-axis, 1 or more |
| layers | int | yes | layers high, 1 or more |
| box_height_mm | float | yes | height of one box, above 0 |

## DoCommand

| Verb | Does | Answers |
|---|---|---|
| status | reports resolved resources | {"resources": {...}, "boxes_packed": int} |
| clear | empties the pallet and record | {"cleared": true} |
| pick | picks the next box | {"picked": true} |
| place | places a box in the next slot | {"slot": int} |
| pack | packs the whole pattern from empty | {"placed": int} |

### Example DoCommand

```json
{"command": "pack"}
```

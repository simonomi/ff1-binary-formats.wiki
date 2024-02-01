RLS is only used in one place to store a list of every fossil in the game.

```
               0x00          0x04          0x08          0x0C
╭───────────────┼─────────────┼─────────────┼─────────────┼────────────┬────────────╮
│ Raw           │ 52 4C 53 00 │ E7 03 00 00 │ 0C 00 00 00 │            │            │
├───────────────┼─────────────┼─────────────┼─────────────┤            │            │
│ Little-endian │ 00534C52    │ 000003E7    │ 0000000C    │ Indexes... │ Fossils... │
├───────────────┼─────────────┼─────────────┼─────────────┤            │            │
│ Formatted     │ "RLS"       │ 999         │ 12          │            │            │
╰───────────────┼─────────────┼─────────────┼─────────────┴────────────┴────────────╯
                ╰╴File format │             ╰╴Constant offset to indexes
                              ╰╴Number of fossils
```
Source: `etc/kaseki_defs`

### Index
Each index is simply an offset that points to the beginning of a fossil.
```
               0x00
╭───────────────┼─────────────╮
│ Raw           │ 7C 26 00 00 │
├───────────────┼─────────────┤
│ Little-endian │ 0000267C    │
├───────────────┼─────────────┤
│ Formatted     │ 9,852       │
╰───────────────┼─────────────╯
                ╰╴Offset to fossil (from RLS+0)
```
Source: `etc/kaseki_defs`

### Fossil
```
               0x00 0x01 0x02 0x03 0x04 0x05 0x06 0x07 0x08          0x0C
╭───────────────┼────┼────┼────┼────┼────┼────┼────┼────┼─────────────┼─────────────╮
│ Raw           │ 01 │ 01 │ 00 │ 00 │ 00 │ 01 │ 00 │ 00 │ 02 00 00 00 │ 12 00 00 00 │
├───────────────┼────┼────┼────┼────┼────┼────┼────┼────┼─────────────┼─────────────┤
│ Little-endian │ 01 │ 01 │ 00 │ 00 │ 00 │ 01 │ 00 │ 00 │ 00000002    │ 00000012    │
├───────────────┼────┼────┼────┼────┼────┼────┼────┼────┼─────────────┼─────────────┤
│ Formatted     │ 1  │ 1  │ 0  │ 0  │ 0  │ 1  │ 0  │ 0  │ 2           │ 18          │
├───────────────┼────┼────┼────┼────┼────┼────┼────┼────┼─────────────┼─────────────┤
│ utf-8         │ "" │ "" │ "" │ "" │ "" │ "" │ "" │ "" │ ""          │ ""          │
╰───────────────┼────┼────┼────┼────┼────┼────┼────┼────┼─────────────┼─────────────╯
                │    │    │    │    │    │    │    │    ╰╴Fossil image╰╴Rock image
                │    │    │    │    │    │    │    ╰╴Always 0
                │    │    │    │    │    │    ╰╴Always 0
                │    │    │    │    │    ╰╴Unknown (only 0 for droppings and some specials)
                │    │    │    │    ╰╴Unknown (only >0 for special vivosaurs)
                │    │    │    ╰╴Destroyable
                │    │    ╰╴Unbreakable
                │    ╰╴Unknown
                ╰╴Exists
```
Source: `etc/kaseki_defs`

# Additional notes
notes

# Found
`etc/kaseki_defs`

# Resources
resources
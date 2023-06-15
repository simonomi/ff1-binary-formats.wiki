MM3 files are indexes that point to components of a 3D model within a larger table. This is done to allow reuse of identical model parts, and for many purposes, allows MM3 files to be treated as 3D model files themselves.

Index 1, 2, and 3 each point to an index within a table (aka a specific file in a [MAR](MAR) archive).

Table file 1, 2, and 3 each point to a [MAR](MAR) archive in the same directory. All known MM3 files have the same value for all three tables, which is typically named `arc`.
```
               0x00          0x04          0x08          0x0C
╭───────────────┼─────────────┼─────────────┼─────────────┼─────────────╮
│ Raw           │ 4D 4D 33 00 │ 19 00 00 00 │ 1C 00 00 00 │ 1A 00 00 00 │
├───────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│ Little-endian │ 00334D4D    │ 00000019    │ 0000001C    │ 0000001A    │
├───────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│ Formatted     │ "MM3"       │ 25          │ 28          │ 26          │
╰───────────────┼─────────────┼─────────────┼─────────────┼─────────────╯
                ╰╴File format ╰╴Index 1     │             ╰╴Index 2
                                            ╰╴Unknown constant

               0x10          0x14          0x18          0x1C
╭───────────────┼─────────────┼─────────────┼─────────────┼─────────────╮
│ Raw           │ 20 00 00 00 │ 1B 00 00 00 │ 24 00 00 00 │ 61 72 63 00 │
├───────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│ Little-endian │ 00000020    │ 0000001B    │ 00000024    │ 00637261    │
├───────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│ Formatted     │ 32          │ 27          │ 36          │ "arc"       │
╰───────────────┼─────────────┼─────────────┼─────────────┼─────────────╯
                │             ╰╴Index 3     │             ╰╴Table file 1
                ╰╴Unknown constant          ╰╴Unknown constant

               0x20          0x24
╭───────────────┼─────────────┼─────────────╮
│ Raw           │ 61 72 63 00 │ 61 72 63 00 │
├───────────────┼─────────────┼─────────────┤
│ Little-endian │ 00637261    │ 00637261    │
├───────────────┼─────────────┼─────────────┤
│ Formatted     │ "arc"       │ "arc"       │
╰───────────────┼─────────────┼─────────────╯
                │             ╰╴Table file 3
                ╰╴Table file 2
```
Data from `model/fieldchar/cha01a_01`

# Additional notes
An example of MM3 files reusing indexes is in the models for Hunter (`model/fieldchar/cha01*`). For instance, T-Rex and Maiasaura Hunter's idle animations share the same Index 1 and 2, but differ for Index 3.

While `model/fieldchar/` and `model/fieldmap/` each only have one table named `arc`, `model/battle/` additionally has `arcdin` and `arcscenecsv`. These two extra tables don't have corresponding MM3 index files, but are instead filled with 3CL files.

As of yet, we do not precisely know what the role of each Index is. Index 3 appears to facilitate color change between Hunter's model variations, but anything more remains to be explored.

# Found in
`model/*`
# MAR
TODO: stuff about mar
```
               00h           04h           08h
╭───────────────┼─────────────┼─────────────┼─────────────────────┬──────────────╮
│ Raw           │ 4D 41 52 00 │ 1C 05 00 00 │                     │              │
├───────────────┼─────────────┼─────────────┤                     │              │
│ Little-Endian │ 0052414D    │ 0000051C    │ MCM File Indexes... │ MCM Files... │
├───────────────┼─────────────┼─────────────┤                     │              │
│ Formatted     │ "MAR"       │ 1308        │                     │              │
╰───────────────┼─────────────┼─────────────┴─────────────────────┴──────────────╯
                ╰╴File Format ╰╴Number of MCM files
```
### MCM File Index
```
               00h           04h
╭───────────────┼─────────────┼─────────────╮
│ Raw           │ E8 28 00 00 │ 20 00 00 00 │
├───────────────┼─────────────┼─────────────┤
│ Little-Endian │ 000028E8    │ 00000020    │
├───────────────┼─────────────┼─────────────┤
│ Formatted     │ 10,472      │ 32          │
╰───────────────┼─────────────┼─────────────╯
                │             ╰╴Decompressed file size
                ╰╴MCM file offset (from MAR+0)
```

# MCM
TODO: stuff about mcm
```
format here
```

# Resources
https://github.com/jianmingyong/Fossil-Fighters-Tool/wiki/Game-Archive-Header
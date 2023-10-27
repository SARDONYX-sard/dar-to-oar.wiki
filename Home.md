# DAR to OAR Converter(GUI & CLI)

## Getting Started for User

- Download latest version.

Click this.
[dar2oar release](https://github.com/SARDONYX-sard/dar-to-oar/releases)

### GUI

Click g_dar2oar.exe

![convert-page](https://github.com/SARDONYX-sard/dar-to-oar/assets/68905624/3aa72784-5980-4e26-87fc-a480e18ea103)
![settings-page](https://github.com/SARDONYX-sard/dar-to-oar/assets/68905624/db67903b-a71e-450c-948d-b422b961df95)

### CLI

Example

```shell
./dar2oar cli --src "./data/Smooth Moveset" --mapping-file "./settings/mapping_table.txt"
```

- Options help

```shell
DAR to OAR Converter CLI

Usage: dar2oar.exe [OPTIONS] --src <SRC>

Options:
      --src <SRC>
          DAR source dir path
      --dist <DIST>
          OAR destination dir path(If not, it is inferred from src)
      --name <NAME>
          mod name in config.json & folder name(If not, it is inferred from src)
      --author <AUTHOR>
          mod author in config.json
      --mapping-file <MAPPING_FILE>
          path to section name table
      --mapping-1person-file <MAPPING_1PERSON_FILE>
          path to section name table(For _1st_person)
      --log-level <LOG_LEVEL>
          log_level trace | debug | info | warn | error [default: error]
      --log-path <LOG_PATH>
          Output path of log file [default: ./convert.log]
      --run-parallel
          use multi thread(Probably effective for those with long DAR syntax. Basically single-threaded is faster.)
  -h, --help
          Print help
  -V, --version
          Print version
```

## What is the mapping file?

DAR priority folder name -> A specific name

### It is interpreted as follows
(As you can see, if there is no corresponding priority folder name, a sequential number will be added at the end.)

Sample

- mapping_table.txt

```c
﻿8000000  Combat
8000001
8000002
// This is a line comment. It is ignored until a line break comes, so you can freely write notes.
8000005
8000005  Female
8001000
8001000  Unarmed
8001010
8001010  Sword
// More to follow below...
```

parse to(As you can see, if there is no corresponding priority folder name, a
sequential number will be added at the end.)

```c
﻿8000000  Combat
8000001  Combat_1
8000002  Combat_2
8000005  Female
8001000  Unarmed
8001010  Sword
// More to follow below...
```

### Convert Result(Mapping table specified)

```txt
Smooth Moveset
    ├─1hm
    ├─2hm
    ├─Axe
    │  └─XPMSE
    ├─Axe+Shield
    │  └─XPMSE
    ├─Axe,
    ├─Base
    ├─Claw
    │  └─XPMSE
    ├─Claw+shield
    │  └─XPMSE
    ├─Dagger
    │  └─XPMSE
    ├─Dagger+Shield
    │  └─XPMSE
    ├─Dual
    │  └─XPMSE
    ├─Dual_1
    │  └─XPMSE
    ├─Dual_2
    ├─Female
    ├─Giant
    ├─Giant_1
    ├─Halberd
    ├─Hammer,
    ├─Javelin
    ├─Javelin+Shield
    ├─Katana
    │  └─XPMSE
    ├─LargeShield
    ├─Mace
    │  └─XPMSE
    ├─Mace+Shield
    │  └─XPMSE
    ├─Non_1
    ├─Non_2
    ├─Pike
    ├─Pike,
    ├─Pike,_1
    ├─Pike_1
    ├─QuarterStaff
    ├─QuarterStaff_1
    ├─Rapier
    │  └─XPMSE
    ├─Rapier+shield
    │  └─XPMSE
    ├─Scythe
    ├─Spear
    ├─Spear+Shield
    │  └─XPMSE
    ├─Spear+Shield_1
    ├─Sword
    │  └─XPMSE
    ├─Sword+Shield
    │  └─XPMSE
    ├─Sword+Shield_1
    │  └─XPMSE
    ├─Sword+Shield_2
    ├─Sword_1
    │  └─XPMSE
    ├─Sword_2
    ├─Unarmed
    ├─Unarmed_1
    │  └─XPMSE
    └─Unarmed_2
```

### Convert Result(Mapping table isn't specified) => The name of the priority folder is used.

```txt
└─Smooth Moveset
    ├─8000001
    ├─8000005
    ├─8001000
    ├─8001010
    │  └─XPMSE
    ├─8001020
    │  └─XPMSE
    ├─8001040
    │  └─XPMSE
    ├─8001041
    ├─8001050
    │  └─XPMSE
    ├─8001055
    │  └─XPMSE
    ├─8001060
    ..........
    ├─8003010
    │  └─XPMSE
    └─8213000
```

## For Developer

Requirements
- Rust: ^1.60
- [tauri prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites)﻿
- Node.js: ^18

### Build commands

- GUI

```bash
﻿npm run dev              # Development mode
npm run build            # Release (See target directory)
```

- CLI

```bash
cargo run                   # Development mode
cargo build --release # Release (See target directory)
```

## ﻿Acknowledgements & Credits

I could not have made this Rust converter without the source of the C# application and the bug report from POST.

Thank you.

- MIT OR Apache-2.0 Copyright (c) 2023 SARDONYX [License](https://github.com/SARDONYX-sard/dar-to-oar/blob/main/LICENSE-MIT)﻿
- Original Application: MIT License Copyright (c) 2023 Allison Payne [MIT License](https://github.com/allison-payne/dar-to-oar/blob/master/LICENSE)
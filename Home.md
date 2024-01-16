# DAR to OAR Converter(GUI & CLI)

## Features

- [x] DAR to OAR conversion(CLI & GUI applications)
- [x] Implemented sub commands (Remove OAR dir, Unhide DAR files)
- [x] Mapping table complements OAR's readability on GUI
- [x] Localization system(Could be customized)
- [x] Could edit JavaScript & CSS

## Getting Started for User

- Download latest version.
  [dar2oar release](https://github.com/SARDONYX-sard/dar-to-oar/releases)

### Hints

- For Windows, select `g_dar2oar_{VERSON}_x64_en-US.msi` or `g_dar2oar_{VERSON}_x64_en-US.msi`

- What is the one marked `DAR_to_OAR_Converter-Windows-Portable.zip`?
It is a compressed file that contains the GUI and CLI, it is not an installer, so it does not automatically install the dependent libraries needed to start the GUI.

### GUI

Click g_dar2oar.exe

![convert-page](https://github.com/SARDONYX-sard/dar-to-oar/assets/68905624/b0074c27-d26b-4ce9-b093-3e8ed20205e4)
![settings-page](https://github.com/SARDONYX-sard/dar-to-oar/assets/68905624/d00ab41b-4fd6-4189-bef6-612fdefae384)

#### How do I customize my translation?

You can customize it by writing JavaScript as follows.

```javascript
(() => {
  // Origin: https://github.com/SARDONYX-sard/dar-to-oar/blob/main/locales/en-US.json
  const i18n = {
    'all-clear-btn': '清除全部输入',
    'conversion-complete': '转换完成',
    'convert-btn': '转换',
    'convert-form-author-name': 'Mod作者名',
    'convert-form-author-name-helper': '[可选]',
    'convert-form-author-placeholder': '作者名',
    'convert-form-dar-helper': '[必填] 包含"DynamicAnimationReplacer"的目录',
    'convert-form-dar-helper2': '"C:\\[...]/Mod Name/" -> 转换第一人称和第三人称',
    'convert-form-dar-helper3': '"[...]/animations/DynamicAnimationReplacer" -> 仅转换第三人称',
    'convert-form-dar-label': 'DAR(src)目录',
    'convert-form-mapping-1st-label': '映射表路径(第一人称用)',
    'convert-form-mapping-helper': '[可选] 指定包含优先级和部分名称对应关系的文件',
    'convert-form-mapping-helper2': '帮助: ',
    'convert-form-mapping-help-link-name': '什么是映射文件？',
    'convert-form-mapping-label': '映射表路径',
    'convert-form-mod-name': 'Mod名称',
    'convert-form-mod-name-helper': '[可选] 推荐使用ASCII(英语)',
    'convert-form-oar-helper': '[可选] 指定OAR的输出位置(例如: "NewMod" -> "NewMod/meshes/[...])"',
    'convert-form-oar-helper2': '如果未指定，OAR将在DAR的同级目录创建。',
    'convert-form-oar-label': 'OAR(dist)目录',
    'converting-btn': '转换中...',
    'css-preset-list-item0': '自定义',
    'css-preset-list-item1': '预设1',
    'css-preset-list-item2': '预设2',
    'css-preset-list-item3': '预设3',
    'css-preset-list-label': '预设',
    'css-preset-list-tooltip': '选择CSS预设',
    'css-preset-list-tooltip2': '注意: 编辑"预设"将覆盖"自定义"',
    'custom-css-label': '当前应用的CSS',
    'custom-js-label': '自定义JavaScript(请勿运行不可信脚本)',
    'editor-mode-list-label': '编辑模式',
    'hide-dar-btn': '隐藏DAR',
    'hide-dar-btn-tooltip': '在转换后，将“.mohidden”添加到DAR的所有文件中，使其不可见(MO2用户专用)',
    'hide-dar-btn-tooltip2': '信息: 如果未指定OAR的输出位置，这特别方便。',
    'log-level-list-label': '日志级别',
    'log-level-list-tooltip': '轻微的日志级别包含更严重的日志级别。(Error ⊂ Info)',
    'log-level-list-tooltip2': 'Debug: 记录转换条件的中间数据',
    'log-level-list-tooltip3': ' Info: 记录转换时间',
    'log-level-list-tooltip4': 'Error: 仅记录严重错误',
    'mapping-wiki-url-leaf': 'wiki#what-is-the-mapping-file',
    'open-log-btn': '查看日志',
    'open-log-dir-btn': '日志(dir)',
    'open-log-tooltip': '打开当前日志文件。(每次启动应用都会轮换到新的日志文件)',
    'open-log-dir-tooltip': '打开日志存储位置。',
    'progress-btn': '进度条',
    'progress-btn-tooltip': '显示详细进度情况',
    'progress-btn-tooltip2': '',
    'remove-oar-btn': '删除OAR',
    'remove-oar-failed': '未找到"OpenAnimationReplacer"目录',
    'remove-oar-specify-error': '未输入DAR或OAR',
    'remove-oar-success': '已删除OAR目录',
    'remove-oar-tooltip': '从OAR(dist)(如果没有则从DAR(src))中搜索并删除OAR目录',
    'run-parallel-btn-tooltip': '使用多线程',
    'run-parallel-btn-tooltip2':
      '注意: 可望获得2倍以上的处理速度，但由于并行处理，线程结束的顺序是无序的，日志写入也是无序的，可读性大幅下降。',
    'run-parallel-label': '并行执行',
    'select-btn': '选择',
    'unhide-dar-btn': 'DAR重新显示',
    'unhide-dar-btn-tooltip': '取消"隐藏DAR"使其重新显示(MO2用户专用)',
    'unhide-dar-failed': '未找到带有扩展名“.mohidden”的文件',
    'unhide-dar-specify-error': '请指定DAR(src)',
    'unhide-dar-success': '已取消DAR的隐藏',
  };

  const setCustomTranslation = () => localStorage.setItem('custom-translation-dict', JSON.stringify(i18n));
  const clearCustomTranslation = () => localStorage.removeItem('custom-translation-dict');

  // You can turn them on and off by deleting the `//` in these functions.
  // Perhaps you may have to reload the file twice to apply it.
  // Key to reload: Ctrl + Shift + r
  // Comment-out toggle key: Ctrl + /
  //
  // clearCustomTranslation();
  setCustomTranslation();
})();
```

Set a key named 'custom-translation-dict' in the localStorage, and enter [en-US.json](https://github.com/SARDONYX-sard/dar-to-oar/blob/main/locales/en-US.json) format Json is embedded in it.

### CLI

#### Example

- Simple

```shell
./dar2oar convert "./test/data/UNDERDOG Animations" --mapping-file "./test/mapping_tables/UnderDog Animations_v1.9.6_mapping_table.txt" --run-parallel --stdout
```

- Multi mods conversion

```powershell
<# Example dir status
D:/Programming/rust/dar-to-oar
  ├─── test
  │     └─── data
  │           ├─── Modern Female Sitting Animations Overhaul
  │           └─── UNDERDOG Animations
  └─── logs
#>

$base_dir = "D:/Programming/rust/dar-to-oar" # Convert target base directory
$bin_dir = "D:/Programming/rust/dar-to-oar/target/release" # Directory with dar2oar.exe

if (!$(Get-Command dar2oar -ErrorAction SilentlyContinue)) {
  # Temporarily pass through to access without specifying an absolute path.
  $env:Path += ";$bin_dir"
}

function Convert-Mods($base, $mods_dir, $log_level) {
  # Create log dir if it doesn't exist.
  if (!$(Test-Path "$base_dir/logs")) {
    New-Item -ItemType Directory "$base_dir/logs"
  }

  Get-ChildItem $mods_dir -Directory |
  ForEach-Object {
    # The following values are expected for `$_.FullName`.
    # - D:/Programming/rust/dar-to-oar/test/data/Modern Female Sitting Animations Overhaul
    # - D:/Programming/rust/dar-to-oar/test/data/UNDERDOG Animations

    # The following values are expected for `$_.Name`.
    # - Modern Female Sitting Animations Overhaul
    # - UNDERDOG Animations
    dar2oar convert $_.FullName `
      --run-parallel `
      --stdout `
      --log-level $log_level `
      --log-path "$base_dir/logs/convert-$($_.Name).log"
    Write-Host ""
  }
}

function Show-Dar($base, $mods_dir, $log_level) {
  if (!$(Test-Path "$base_dir/logs")) {
    New-Item -ItemType Directory "$base_dir/logs"
  }

  Get-ChildItem $mods_dir -Directory |
  ForEach-Object {
    dar2oar unhide-dar $_.FullName `
      --stdout `
      --log-level $log_level `
      --log-path "$base_dir/logs/convert-$($_.Name).log"
    Write-Host ""
  }
}

function Remove-Oar($base, $mods_dir, $log_level) {
  if (!$(Test-Path "$base_dir/logs")) {
    New-Item -ItemType Directory "$base_dir/logs"
  }

  Get-ChildItem $mods_dir -Directory |
  ForEach-Object {
    dar2oar remove-oar $_.FullName `
      --stdout `
      --log-level $log_level `
      --log-path "$base_dir/logs/convert-$($_.Name).log"
    Write-Host ""
  }
}

function Get-Help() {
  dar2oar --help
  dar2oar --help
  dar2oar convert --help
  dar2oar remove-oar --help
  dar2oar unhide-dar --help
}

# Convert-Mods $base_dir "$base_dir/test/data" "debug"
# Remove-Oar  $base_dir "$base_dir/test/data" "debug"
# Show-Dar $base_dir "$base_dir/test/data" "debug"
Get-Help
```

#### CLI Help

```shell
dar2oar 0.4.0
DAR to OAR Converter CLI

USAGE:
    dar2oar.exe <SUBCOMMAND>

OPTIONS:
    -h, --help       Print help information
    -V, --version    Print version information

SUBCOMMANDS:
    convert       Convert DAR to OAR
    help          Print this message or the help of the given subcommand(s)
    remove-oar    Find and delete `OpenAnimationReplacer` directory
    unhide-dar    Unhide all files in the `DynamicAnimationReplacer` directory by removing the
                      `mohidden` extension
    Finished release [optimized] target(s) in 0.74s
     Running `target\release\dar2oar.exe convert --help`
```

```shell
dar2oar.exe-convert
Convert DAR to OAR

USAGE:
    dar2oar.exe convert [OPTIONS] <SRC>

ARGS:
    <SRC>
            DAR source dir path

OPTIONS:
        --author <AUTHOR>
            Mod author in config.json

        --dist <DIST>
            OAR destination dir path(If not, it is inferred from DAR path)

    -h, --help
            Print help information

        --hide-dar
            After conversion, add ".mohidden" to all DAR files to hide them(For MO2 user)

        --log-level <LOG_LEVEL>
            Log level

            trace | debug | info | warn | error

            [default: error]

        --log-path <LOG_PATH>
            Output path of log file

            [default: ./convert.log]

        --mapping-1person-file <MAPPING_1PERSON_FILE>
            Path to section name table(For _1st_person)

        --mapping-file <MAPPING_FILE>
            Path to section name table

            - See more details
            https://github.com/SARDONYX-sard/dar-to-oar/wiki#what-is-the-mapping-file

        --name <NAME>
            Mod name in config.json & directory name(If not, it is inferred from DAR path)

        --run-parallel
            Use multi thread

            [Note] More than twice the processing speed can be expected, but the concurrent
            processing results in thread termination timings being out of order, so log writes will
            be out of order as well, greatly reducing readability of the logs.

        --stdout
            Log output to stdout as well
    Finished release [optimized] target(s) in 0.72s
     Running `target\release\dar2oar.exe remove-oar --help`
```

```shell
dar2oar.exe-remove-oar
Find and delete `OpenAnimationReplacer` directory

USAGE:
    dar2oar.exe remove-oar [OPTIONS] <TARGET_PATH>

ARGS:
    <TARGET_PATH>
            Path containing the "OpenAnimationReplacer" directory

OPTIONS:
    -h, --help
            Print help information

        --log-level <LOG_LEVEL>
            Log level

            trace | debug | info | warn | error

            [default: error]

        --log-path <LOG_PATH>
            Output path of log file

            [default: ./convert.log]

        --stdout
            Log output to stdout as well
    Finished release [optimized] target(s) in 0.70s
     Running `target\release\dar2oar.exe unhide-dar --help`
```

```shell
dar2oar.exe-unhide-dar
Unhide all files in the `DynamicAnimationReplacer` directory by removing the `mohidden` extension

USAGE:
    dar2oar.exe unhide-dar [OPTIONS] <DAR_DIR>

ARGS:
    <DAR_DIR>
            DAR directory containing files with ".mohidden" extension

OPTIONS:
    -h, --help
            Print help information

        --log-level <LOG_LEVEL>
            Log level

            trace | debug | info | warn | error

            [default: error]

        --log-path <LOG_PATH>
            Output path of log file

            [default: ./convert.log]

        --stdout
            Log output to stdout as well
```

## What is the mapping file?

DAR priority folder name -> A specific name

Sample is [here](https://github.com/SARDONYX-sard/dar-to-oar/tree/main/test/mapping_tables)

### 1 It is interpreted as follows

Sample

- mapping_table.txt

```c
﻿8000000  Combat
8000001
8000002
// This is a line comment. It is ignored until a line break comes, so you can freely write notes.
8000005  Female
8001000  Unarmed
8001010  Sword
// More to follow below...
```

### 2 Parse to...

(As you can see, if there is no corresponding priority folder name, a sequential number will be added at the end.)

```c
﻿8000000  Combat
8000001  Combat_1
8000002  Combat_2
8000005  Female
8001000  Unarmed
8001010  Sword
// More to follow below...
```

### 3.1. Convert Result(Mapping table specified)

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

### 3.2 Convert Result(Mapping table isn't specified) => The name of the priority folder is used.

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

If it is too much trouble to set up an environment, you can also fork the system and build it with github CI by typing `git tag -s "100.0.0"`.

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

### Static link as library

If you can use Rust, you can easily incorporate my code into your software as a library.

See [dar2oar_core readme](https://github.com/SARDONYX-sard/dar-to-oar/tree/main/dar2oar_core)

## ﻿Acknowledgements & Credits

I could not have made this Rust converter without the source of the C# application and the bug report from POST.

Thank you.

- MIT OR Apache-2.0 Copyright (c) 2023 SARDONYX [License](https://github.com/SARDONYX-sard/dar-to-oar/blob/main/LICENSE-MIT)﻿
- Original Application: MIT License Copyright (c) 2023 Allison Payne [MIT License](https://github.com/allison-payne/dar-to-oar/blob/master/LICENSE)
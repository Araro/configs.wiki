## Context Menu
On this page you will find information and keyboard shortcuts for the terminator application for Ubuntu.

[Terminator's documentation](https://terminator-gtk3.readthedocs.io/en/latest/index.html)

## Copy/Paste

| Action | Default Shortcut |
| ------ | ------ | 
| Copy | `Shift` + `Ctrl` + `C` | 
| Paste | `Shift` + `Ctrl` + `V` |

## Navigating Around

| Action | Option | Default Shortcut |
| ------ | ------ | ------ | 
| Move focus | _Up_, _Down_, _Left_, _Right_ | `Alt` + _`< Arrow >`_ |
| Cycle to terminal | _Next_, _Prev_ | (`Shift`+)`Ctrl` + `Tab` |
| Focus to terminal | _Next_, _Prev_ | `Shift` + `Ctrl` + `N`/`P` |
| Switch to tab # | | `1` to `10` |	 
| Switch tab | _Previous_, _Next_ | `Ctrl` + `PgUp`/`PgDn` |
| Context menu | | `Menu Key` |
| Help<sup>[1](#myfootnote1)</sup> | | `F1` |


## Layout

| Action | Option | Default Shortcut |
| ------ | ------ | ------ | 
| New instance<sup>[2](#myfootnote2)</sup> | | `Super` + `I` |
| New window | | `Shift` + `Ctrl` + `I` |
| New Tab | | `Shift` + `Ctrl` + `T` |
| Split terminal | _Horizontally_, _Vertically_ | `Shift` + `Ctrl` + `O`/`E` |
| Hide window<sup>[3](#myfootnote3)</sup> | | `Shift` + `Ctrl` + `Alt` + `A` |
| Close window | | `Shift` + `Ctrl` + `Q` |
| Close terminal | | `Shift` + `Ctrl` + `W` |
| Toggle fullscreen | | `F11` |
| Resize terminal | _Up_, _Down_, _Left_, _Right_ | `Shift` + `Ctrl` + `<Arrow>` |
| Rotate terminals | _(Anti-)Clockwise_ | (`Shift`+)`Super` + `R` |
| Move Tab | _Left_, _Right_ | `Shift` + `Ctrl` + `PgUp`/`PgDn` |
| Zoom terminal | | `Shift` + `Ctrl` + `Z` |
| Maximise terminal | | `Shift` + `Ctrl` + `X` |

## Resetting the terminal

| Action | Default Shortcut |
| ------ | ------ | 
| Reset | `Shift` + `Ctrl` + `R` |
| Reset + Clear | `Shift` + `Ctrl` + `G` |


***
<a name="myfootnote1">[1]</a>: *Although as you’re reading this, I guess you figured that one out!*

<a name="myfootnote2">[2]</a>: *This is a separate process. As such, drag and drop will not work to or from this new window, or subsequent windows launched using the `Shift+Ctrl+I` while the focus is in the new instance.*

<a name="myfootnote3">[3]</a>: *Hide window will currently only work on the first window of the first terminator instance that you start. That is because at present it binds the shortcut globally (it has to, or it cannot unhide) and this can only be done once. This may change in future.*
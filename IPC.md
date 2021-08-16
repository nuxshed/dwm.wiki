This build of dwm implements inter-process communication through a UNIX socket. This allows us to query the window manager for information, listen for events such as tag changes or layout changes, as well as send commands to control the window manager from other programs/scripts.

## Supported IPC Messages
- Run user-defined command: `run_command`
- Get list of layouts: `get_layouts`
- Get list of tags: `get_tags`
- Get the properties of all of the monitors: `get_monitors`
- Get the properties of a specific dwm client: `get_dwm_client <client_id>`
- Subscribe to an event: `subscribe [events]`

<br>

### `dwmc`
`dwmc` is the cli program that supports all of the IPC Messages listed above.

<br>

### IPCCOMMAND Macro Format
```c
  IPCCOMMAND(  view,           1,                 {ARG_TYPE_UINT}   ),
               ^^^^            ^                  ^^^^^^^^^^^^^^^
            Function     # of Arguments       Array of Argument Types
```

### Argument Types

```c
typedef enum ArgType {
  ARG_TYPE_NONE = 0,
  ARG_TYPE_UINT = 1,
  ARG_TYPE_SINT = 2,
  ARG_TYPE_FLOAT = 3,
  ARG_TYPE_PTR = 4,
  ARG_TYPE_STR = 5
} ArgType;
```

<br>

#### Patches:
based on the [dwm-ipc](https://github.com/mihirlad55/dwm-ipc) patch by [Mihir Lad](https://github.com/mihirlad55)


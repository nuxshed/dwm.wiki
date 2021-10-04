Scratchpads are windows that you can launch and hide using simple keybindings.

![scratchpads.gif](features/scratchpads/scratchpad.gif)

## Features

- launch an application and toggle visibility with a keybinding
- scratchpads can be tiled or floating
- arbitrary windows can be assigned to a scratch key
- assign multiple windows to a scratch key, toggle them on and off in unison
- toggling the scratchpad on another monitor moves the scratchpad across and centers it on the
  screen
- toggling multiple scratchpads on another monitor moves the scratchpads across with positions
  relative to the aspect ratio of the two monitors
- toggling multiple scratchpads where windows reside on separate monitors leaves scratchpads in place

<br>

## Defining Scratchpads

The `SCRATCHKEYS` macro can be used to define scratchpads

```c
#define SCRATCHKEYS(KEY,CMD) \
	{ MODKEY,                      KEY,      togglescratch,     {.v = CMD } }, \
	{ MODKEY|Ctrl,                 KEY,      setscratch,        {.v = CMD } }, \
	{ MODKEY|Ctrl|Shift,           KEY,      removescratch,     {.v = CMD } }, \
```

You can set an explicit title to help match for client rules

```c
static const char *scratchcmd1[] = {"a", "kitty", "--title", "Scratchpad [a]", NULL};
static const char *scratchcmd2[] = {"s", "kitty", "--title", "Scratchpad [s]", NULL};
static const char *scratchcmd3[] = {"d", "kitty", "--title", "Scratchpad [d]", NULL};
```

The `SCRATCHKEYS` macro can be used in `keys[]` as such

```c
static Key keys[] = {
	SCRATCHKEYS( XK_a, scratchcmd1)
	SCRATCHKEYS( XK_s, scratchcmd2)
	SCRATCHKEYS( XK_d, scratchcmd3)
};
```

### Using floatpos with scratchpads

[floatpos](floatpos) can be used to set a predefined size and position for floating scratchpads

```c
static const Rule rules[] = {
	...
	{.title = "Scratchpad [a]", .isterminal = 1, .isfloating = 1, .floatpos = "50% 50% 50% 65%", .scratchkey = 'a'},
	{.title = "Scratchpad [s]", .isterminal = 1, .isfloating = 1, .floatpos = "22% 77% 40% 40%", .scratchkey = 's'},
	{.title = "Scratchpad [d]", .isterminal = 1, .isfloating = 1, .floatpos = "50% 50% 75% 85%", .scratchkey = 'd'},
	...
};
```  
<br>

#### Patch:

[renamedscratchpads](https://github.com/bakkeby/patches/wiki/renamedscratchpads) from [bakkeby](https://github.com/bakkeby)

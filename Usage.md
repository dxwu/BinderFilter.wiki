`usage: binderfilter.py [-h] [-s] [-m MESSAGE] [-u UID] [-a ACTION]`
                       `[--modify-data MODIFYDATA] [--context CONTEXT]`
                       `[--context-type CONTEXTTYPE]`
                       `[--context-value CONTEXTVALUE] [-p] [-f] [-c] [-q] [-b]`
                       `[-o] [-i] [-d [LEVELONCE [LEVELONCE ...]]]`
                       `[-e [LEVELFOREVER [LEVELFOREVER ...]]] [-g PACKAGENAME]`
                       `[-j] [-k] [-w] [-x] [-y] [-z] [--print-command-args]`

`Android Binder IPC hook and parser.`

`optional arguments:`
  `-h, --help            show this help message and exit`
  `-s, --set-policy      Set BinderFilter policy. Required: --message-contains,`
                        `--uid, --action.`
  `-m MESSAGE, --message-contains MESSAGE`
                        `Set BinderFilter policy: Message to filter on. I.e.`
                        `"android.permission.CAMERA"`
  `-u UID, --uid UID     Set BinderFilter policy: Uid to filter on. I.e.`
                        `"10082". Find corresponding Uid for packagename with`
                        `--get-uid-for [name]`
  `-a ACTION, --action ACTION`
                        `Set BinderFilter policy: Action to perform. 0:`
                        `Block,1: Unblock, 2: Modify, 3: Unmodify`
  `--modify-data MODIFYDATA`
                        `Set BinderFilter policy: data to modify message with.`
                        `Required if --action=3`
  `--context CONTEXT     Set BinderFilter policy: context. Default to`
                        `CONTEXT_NONE. Use the --print-command-args flag to see`
                        `possible values.`
  `--context-type CONTEXTTYPE`
                        `Set BinderFilter policy: context type. Required if`
                        `--context is not CONTEXT_NONE. 1: integer, 2: string`
  `--context-value CONTEXTVALUE`
                        `Set BinderFilter policy: context value. Required if`
                        `--context is not CONTEXT_NONE. If --context-type=1,`
                        `use 1: ON, 2: OFF`
  `-p, --print-policy    Print current BinderFilter policy`
  `-f, --print-policy-formatted`
                        `Print current BinderFilter policy nicely`
  `-c, --print-system-context`
                        `Print current system context values`
  `-q, --disable-ipc-buffers`
                        `Disable BinderFilter parsing and printing of IPC`
                        `buffer contents`
  `-b, --enable-ipc-buffers`
                        `Enable BinderFilter parsing and printing of IPC buffer`
                        `contents. This is computationally expensive.`
  `-o, --print-ipc-buffers-once`
                        `Print Android IPC buffer contents`
  `-i, --print-ipc-buffers-forever`
                        `Print Android IPC buffer contents forever`
  `-d [LEVELONCE [LEVELONCE ...]], --print-logs-once [LEVELONCE [LEVELONCE ...]]`
                        `Print Binder system logs. Optional argument for the`
                        `specific level of Kernel debug level. Use the --print-`
                        `command-args flag to see possible values.`
  `-e [LEVELFOREVER [LEVELFOREVER ...]], --print-logs-forever [LEVELFOREVER [LEVELFOREVER ...]]`
                        `See --print-logs-once`
  `-g PACKAGENAME, --get-uid-for PACKAGENAME`
                        `Get UID for an application (string contains)`
  `-j, --print-permissions`
                        `Print all Android system permissions from the`
                        `packagemanager`
  `-k, --print-applications`
                        `Print all Android applications installed`
  `-w, --disable-block-and-modify-messages`
                        `Disable BinderFilter from blocking and modifying IPC`
                        `messages. BinderFilter can still parse and log IPC`
                        `messages if --enable-ipc-buffers is set`
  `-x, --enable-block-and-modify-messages`
                        `Enable BinderFilter to block and modify IPC messages`
  `-y, --disable-binder-filter`
                        `Disable BinderFilter completely`
  `-z, --enable-binder-filter`
                        `Enable BinderFilter (This is required for any`
                        `functionality`
  `--print-command-args  Print command argument values for --context and`
                        `--print-logs-once.`

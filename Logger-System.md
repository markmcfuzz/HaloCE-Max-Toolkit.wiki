The toolkit uses a structured **logger** for all its messages. It prints to the **MaxScript Listener** and can also save the output to a log file, which makes it much easier to report bugs or understand why an import or export failed.

Logging is **disabled by default**, because printing many messages can slow down big imports.

<br>

## Enabling the Logger

Go to **Halo CE Toolkit -> Settings -> General Settings -> Developer**:

| Setting | Description |
|---------|-------------|
| **Enable Debug Logging** | Prints the log messages in the MaxScript Listener (**F11**). |
| **Save Log File** | Saves the log messages to a file. |

> [!TIP]
> When you report a bug, enable both options, repeat the steps that cause the problem and attach the log file to your [issue](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/issues).

<br>

## Log Levels

Each message has a level. Levels can be enabled or disabled one by one in `config.ini`.

| Level | Key | Used for |
|-------|-----|----------|
| `INFO` | `info` | General progress: files opened, objects created, times. |
| `WARN` | `warning` | Something unexpected that doesn't stop the task (missing texture, skipped node). |
| `ERROR` | `error` | Something that makes the task fail. |
| `DEBUG` | `debug` | Detailed values, useful to debug a specific problem. |
| `TRACE` | `trace` | Very detailed internal information. |
| (none) | `default` | Section titles like `=== IMPORTING STRUCTURE BSP DATA ===`. |

Example output:

```
28/10/2026 18:42:10 === IMPORTING STRUCTURE BSP DATA ===
28/10/2026 18:42:10 INFO Shader found: 'levels\test\bloodgulch\shaders\grass'
28/10/2026 18:42:10 WARN Texture not found: 'data\levels\test\bloodgulch\bitmaps\grass_detail'
28/10/2026 18:42:11 INFO BSP portals built: 42 mesh(es)
```

<br>

## Log Files

When **Save Log File** is enabled, each tool writes its own log file, named after the script that runs it:

```
Documents\HCE Max Toolkit\logs\import_gbxmodel.log
Documents\HCE Max Toolkit\logs\import_structure_bsp.log
Documents\HCE Max Toolkit\logs\export_jms.log
...
```

New messages are added at the end of the file. Delete the file if you want to start a clean log.

<br>

## config.ini Options

The `[logger]` section of `Documents\HCE Max Toolkit\config.ini`:

```ini
[logger]
enable_logging=0
debug=1
info=1
warning=1
error=1
default=1
trace=1
enable_save_log_file=0
; log_file=logs\\importer.log
```

| Key | Description |
|-----|-------------|
| `enable_logging` | Prints the messages in the MaxScript Listener (same as **Enable Debug Logging**). |
| `debug`, `info`, `warning`, `error`, `default`, `trace` | Enables or disables each level in the Listener. |
| `enable_save_log_file` | Saves the messages to a file (same as **Save Log File**). |
| `log_file` | Folder of the log files. The file name is replaced by the name of the script. |

The `log_file` path supports these variables:

| Variable | Value |
|----------|-------|
| `{username}` | Current Windows user name |
| `{documents}` | Current user's Documents folder |
| `%VARNAME%` | Any Windows environment variable, for example `%USERPROFILE%` or `%TEMP%` |

Examples:

```ini
log_file={documents}\\HCE Max Toolkit\\logs\\importer.log
log_file=%USERPROFILE%\\Documents\\HCE Max Toolkit\\logs\\importer.log
log_file=C:\\MyLogs\\importer.log
```

<br>

## For Developers

The logger is available as a global `logger` struct in every toolkit script.

```maxscript
-- Load the config at the start of the script, so the log file is named after it
scriptName = getFilenameFile (getThisScriptFilename())
logger.loadConfig callerScriptName:scriptName

logger.log   "=== MY TOOL ==="
logger.info  "Imported {} nodes in {} ms" args:#(nodeCount, elapsed)
logger.warn  "Node not found: '{}'" args:#(nodeName)
logger.error "Cannot open file: {}" args:#(filePath)
logger.debug "Position: {}" args:#(pos)
logger.trace "Entering readBlock"
```

- Each `{}` in the text is replaced by the next value of `args`.
- A timestamp and the level are added automatically.

---

<br>

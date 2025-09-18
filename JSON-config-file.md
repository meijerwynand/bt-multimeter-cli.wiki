## Config.json Field Reference

This section documents every config.json key, lists all valid option values (where applicable), and describes their use in the Python codebase—making it easy to author, validate, and troubleshoot any configuration.

***

| config_value        | Valid Options / Type                        | Purpose / Usage                                                                                      |
|---------------------|---------------------------------------------|------------------------------------------------------------------------------------------------------|
| **model**           | `str`                                       | Device model name. Appears in debug/device info output; for user reference only.                     |
| **name**            | `str`                                       | Human-readable device name. Used in summary/debug output.                                            |
| **manufacturer**    | `str`                                       | Device manufacturer. Only for info/debug; not required for decoding logic.                           |
| **chipset**         | `str`                                       | Underlying MCU/SoC. For info/debug and protocol mapping.                                             |
| **decoder**         | e.g. `"ZT5BDecoder"`                        | Name of decoder class to use (must match a class in Python scripts, like `dmm_decoder.py`).          |
| **xorkey**          | `hex string` (e.g. `"abcdef123456..."`)     | XOR key for packet decoding; used by the decoder to unmask BLE packets.                              |
| **char_uuid**       | GATT UUID string (e.g. `"0000fff4-..."`)    | BLE characteristic UUID used for notifications. Obtained via device probe.                           |
| **debug.device_info**| `true` / `false`                           | If `true`, CLI prints extended device/config info on start. Used for troubleshooting.                 |
| **debug.icons**     | `true` / `false`                            | If `true`, shows debug for decoded icon bits (uses DMMDebugDisplay).                                 |
| **debug.segments**  | `true` / `false`                            | If `true`, prints segment/digit region debug info (for protocol mapping).                            |
| **debug.packet**    | `true` / `false`                            | If `true`, prints final decoded packet dict after processing.                                        |
| **output.destination** | `"stdout"`, `"file"`, `"websocket"`       | Where to send outputs: terminal, file, or streaming (supported in `output_handler.py`).              |
| **output.format**   | `"csv"`, `"json"`, `"json-pp"`              | Format for record output: CSV file/stream, flat JSON, or pretty-printed JSON (one per line/record).  |
| **output.fields**   | List of field names (e.g. `["timestamp", "mode", ...]`) | Column names for each record in output; must be valid keys from decoded/interpreted packet.   |
| **output.output_file** | `str` (filesystem path)                  | File path if output destination is `"file"`. Ignored otherwise.                                      |
| **output.websocket_url** | `str` (URL)                            | URL for websocket stream if `destination` is `"websocket"` (future/prototype only).                  |
| **output.newline_flush** | `true` / `false`                       | Force flush after each output line—useful for log streaming.                                         |
| **regions.icon**    | List of ints: `[start, end, ...]`           | Bit-index region(s) for icon extraction. Used by decoder logic for field splitting.                  |
| **regions.segment** | List of ints: `[start, end]`                | Bit-index range for segment decoding (7-seg digits). Used by the decoder for value extraction.       |
| **icon_table**      | List of `str` labels                        | Labels for each icon bit; index corresponds to bit position in region. Appears in decoded packet.    |
| **descriptions**    | `{icon: description}` mapping               | Maps icon names to verbose descriptions for output/UI/logging.                                       |
| **units**           | `{icon: unit_str}` mapping                  | Maps icon names to measurement units (e.g., `"icon_V": "V"`). Used by the interpreter.               |
| **unicode**         | `{icon: unicode_glyph}` mapping             | Maps icon names to Unicode symbols for UI/pretty output.                                             |
| **mode_label_map**  | `{mode_name: [icon1, icon2, ...]}`          | For each mode, the set of icons required for matching. Used by interpreter for mode inference.       |
| **digit_table**     | `{bitstring: digit_or_char}`                | Maps 7-segment bit patterns (as strings) to digits/letters; required for decoding measurement value. |

***

### Key Notes and Usage Patterns

- **All output and debug options (destination, format, fields, flush, debug flags) are passed directly to `OutputHandler` and debug display classes—so any change in config takes immediate effect with no Python code changes needed.**
- **Options for output format** (`"csv"`, `"json"`, `"json-pp"`) and destination (`"stdout"`, `"file"`, `"websocket"`) are strictly enforced in the handler code. Invalid options will raise a `ValueError` upon initialization.
    - `"json-pp"` means pretty-printed, *one record per line* JSON—for easy reading, not bulk log import.
- **Fields listed in `output.fields`** must be present in the data returned by the decoder/interpreter (`timestamp`, `mode`, `value`, `unit`, `icons`, etc.). Add custom fields in both config and the output dictionary in your notifications handler if needed.
- **Debug flags** (`debug.icons`, etc.) are checked before each major debug-print in the CLI’s main notification loop.
- **BLE/protocol regions and tables** (`regions.icon`, `regions.segment`, `icon_table`, `digit_table`) are consulted in every decode operation. Their accuracy is critical for successful parsing; update these after each probe/debug session for a new device.

***

### Example: Valid Output Node

```json
"output": {
  "destination": "file",
  "format": "csv",
  "fields": ["timestamp", "mode", "value", "unit"],
  "output_file": "log.csv",
  "newline_flush": true
}
```

**Invalid Example (will throw error in code):**
```json
"output": {
  "destination": "file",
  "format": "xml"     // not supported: must be "csv", "json", or "json-pp"
}
```

***

# Saving a connection design

Loaded from [`SKILL.md`](../SKILL.md) step 6: read it before saving a checked connection as a file.

`standalone.connection.save` saves the session's last checked connection to the user's SkyCiv files, as
a file that opens in Connection Design. New on 2026-12-04; verified live the same day (with `options.dev`).

It shares its save code with [`standalone.baseplate.save`](../../baseplate/references/save.md) and takes
the same arguments. Put it after the check in the same request:

```json
"functions": [
  { "function": "standalone.connection.start" },
  { "function": "standalone.connection.check", "arguments": { "modal_data": { "...": "..." }, "...": "..." } },
  { "function": "standalone.connection.save", "arguments": { "name": "Warehouse - Shear tab W18x50 to W14x90", "path": "Projects/Warehouse", "project_name": "Warehouse", "return_uid_url": true } }
]
```

| Argument | Type | Description |
|---|---|---|
| `name` | string | File name. Same rules as base plates: **can't contain `/ \ $ % + .` quotes or `?`** (write a decimal point another way, e.g. `29,8`). |
| `path` | string | Folder in the user's files. |
| `project_uid` | string | Optional. Also add the file to this Project Manager project. |
| `project_name` | string | Optional. The same, by project name (instead of `project_uid`). |
| `return_uid_url` | boolean | `true`: `data` is the file's link, as for base plates. |

- **Uses 0 API credits.** The check is the credit.
- **`data`** (with `return_uid_url: true`) is the file's link in Connection Design,
  `https://<host>/design/connection?u=<file_uid>`. Its `u=` value is the `file_uid` for
  [`project-manager`](../../project-manager/SKILL.md). `msg` names the folder it was saved in. A check and
  save take ~10 s.
- **If Connection Design can't save through the API** in your environment, the call returns `status: 1`
  with *"Saving isn't supported on the connection design page through the API yet."* Fall back to the
  calculation report link and tell the engineer the design wasn't saved.
- **An API without the function refuses the whole request** (*"Invalid API input: The function
  'standalone.connection.save' does not exist"*), the check included. Send the check again without the save.
- **A failed check stops the save**, as for every function after a failed one in a request.
- **The same `name` and `path` overwrite the file and keep its `file_uid`**, as base plate saves do
  (verified: two saves, one link). A new name makes a new file.
- **Seen on dev:** right after a deploy the API answered *"Something went wrong and your API Request could
  not be processed"* in under 2 s for every request, check-only included, for about a minute. That's the
  server, not the save: try again shortly.

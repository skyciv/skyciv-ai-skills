# Saving a base plate design

Loaded from [`SKILL.md`](../SKILL.md) step 6: read it before saving a checked design as a file.

`standalone.baseplate.save` saves the session's last checked design to the user's SkyCiv files, as a
file that opens in Base Plate Design. Not in the API docs; verified live 2026-12-04. Put it after the
check in the same request:

```json
"functions": [
  { "function": "standalone.baseplate.start" },
  { "function": "standalone.baseplate.check", "arguments": { "design_code": "Australian", "...": "..." } },
  { "function": "standalone.baseplate.save", "arguments": { "name": "Warehouse - Base plate BP1 200 UB 29,8", "path": "Projects/Warehouse", "return_uid_url": true } }
]
```

| Argument | Type | Description |
|---|---|---|
| `name` | string | File name. **Can't contain `/ \ $ % + .` quotes or `?`**: write a decimal point another way (`29,8`). A bad name returns `status: 1`, *"key 'name' is required and cannot contain /, \, $, %, +, ., quotes or ?"*. |
| `path` | string | Folder in the user's files, e.g. `"SkyCiv Intelligence/plan_pour"`. Created if missing. |
| `project_uid` | string | Optional (new 2026-12-04, not yet verified live). Also add the file to this Project Manager project. |
| `project_name` | string | Optional (same). The same, by project name instead of `project_uid`. |
| `return_uid_url` | boolean | `true`: `data` is the file's link. |

- **`data` is a link string**, `https://<host>/design/base-plate/v2?u=<file_uid>` (`platform.skyciv.com`,
  or `dev.skyciv.com` with `options.dev`). The `u=` value is the `file_uid` for
  [`project-manager`](../../project-manager/SKILL.md) `addFiles`; the file's `module` there is `baseplate_design`.
- **The same `name` and `path` overwrite the file** and keep its `file_uid` (verified: two saves, one uid).
  So a save after every round of a sizing loop costs nothing extra and the file holds the last round.
- **A failed check stops the save:** *"Function did not run because an earlier function failed to run."*
- **The save uses 0 API credits**; the check is the credit.
- **`project_uid` / `project_name` add the file to a project in the same call**, so no separate
  `project_manager.addFiles` is needed. Whether a second save into the same project adds a duplicate entry
  (as `addFiles` does) isn't verified yet: check `project_manager.getData` after the first repeat save.
- Connections save the same way: [`standalone.connection.save`](../../connection/references/save.md).

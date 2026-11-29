# Command reference

From the repository root, run `python -m pip install .` to use the commands in
this checkout. Invoke the CLI as `rsl [connection options] GROUP COMMAND [arguments]`
or replace `rsl` with `python -m rslsync.cli`.

```sh
rsl --help
rsl folder --help
rsl folder get-link --help
```

## Connect to Resilio Sync

Supply the Resilio Sync Web UI address and login. Place connection options before
the command group.

| Option | Meaning |
| --- | --- |
| `-h`, `--help` | Show available groups, commands or options at the current level. |
| `--url URL` | Base URL of the Web UI. This takes precedence over `--host` and `--port`. The client appends `gui/`, so use a trailing slash after any reverse-proxy path prefix. |
| `--host HOST` | Host used to build an HTTP URL. Defaults to `localhost`. |
| `--port PORT` | Port used to build the URL. Defaults to `8888`. |
| `-u`, `--username USER` | Web UI username. |
| `-p`, `--password PASSWORD` | Web UI password. |
| `-c`, `--config FILE` | Read all connection settings from a JSON file. This takes precedence over the other connection options. |

The JSON config requires `username` and `password` keys. Use a `url` key for a
complete base URL, or `host` and `port` keys for an HTTP URL. The defaults
produce `http://localhost:8888`. Copy the [example config](../config.json.example)
to `config.json` and fill in your Web UI login.

```sh
rsl --config config.json general get-version
rsl --config config.json folder list --no-discovery
```

Commands print strings as plain text and other non-None results as JSON on
standard output. Argument errors and raised request errors exit with a nonzero
status.

## Read the command tables

In each table, the CLI name follows its group, as in `rsl file list`. Square
brackets mark optional arguments. A slash between a flag and its `--no-` form
means to choose one of them.

Use the Python column after `client.<group>.`. The signatures show the defaults
for both Python and the CLI.

```python
from rslsync import RslClient

client = RslClient("http://localhost:8888/", "admin", "your-web-ui-password")
folders = client.folder.list(discovery=False)
version = client.general.get_version()
```

CLI values marked `JSON` below are JSON text. For settings and preferences,
pass a JSON object on the CLI or a dict or JSON object string in Python. Use keys
supported by your Resilio Sync Web UI. For known hosts, repeat
`--known-hosts HOST` for each address, for example `--known-hosts 192.0.2.10:6881 --known-hosts 192.0.2.20:6881`.
In Python, pass a list of address strings.

## `file`

Manage individual file share jobs. Use a job ID from `file list` or the ID
returned by `file add`. File paths refer to the Resilio Sync host.

| CLI command | CLI arguments | Python method | What it does |
| --- | --- | --- | --- |
| `add` | `--file-path PATH --expire-days DAYS` | `add(file_path, expire_days)` | Share a file for the given number of days and return the job ID. Enter whole days on the CLI. |
| `get-default-path` | — | `get_default_path()` | Get the default path for file share jobs. |
| `get-known-hosts` | `--job-id ID` | `get_known_hosts(job_id)` | Get the known hosts for a share job. |
| `get-link` | `--job-id ID` | `get_link(job_id)` | Get a sharing link for a job. |
| `get-preferences` | `--job-id ID` | `get_preferences(job_id)` | Read a share job's preferences. |
| `list` | — | `list()` | List file share jobs. |
| `remove` | `--job-id ID` | `remove(job_id)` | Remove a file share job. |
| `set-known-hosts` | `--job-id ID --known-hosts HOST` | `set_known_hosts(job_id, known_hosts)` | Replace a share job's known-host list. |
| `set-preferences` | `--job-id ID --preferences JSON` | `set_preferences(job_id, preferences)` | Set a share job's preferences. |

## `folder`

Manage shared folders. Use the folder name and ID reported by `folder list`.

| CLI command | CLI arguments | Python method | What it does |
| --- | --- | --- | --- |
| `add` | `--path PATH [--secret SECRET] [--selectivesync / --no-selectivesync] [--encrypted / --no-encrypted]` | `add(path, secret='', selectivesync=False, encrypted=False)` | Create a shared folder with the specified path, secret and sync options. |
| `add-advanced` | `--path PATH [--selectivesync / --no-selectivesync]` | `add_advanced(path, selectivesync=False)` | Add a folder with advanced permission control. |
| `add-local` | `--origin-folder-id ID --path PATH [--readonly / --no-readonly] [--selective-sync / --no-selective-sync]` | `add_local(origin_folder_id, path, readonly=True, selective_sync=False)` | Add a local share from an existing folder. Use `--no-readonly` for read-write access. |
| `check-secret` | `--secret SECRET` | `check_secret(secret)` | Validate a folder share secret. |
| `generate-secret` | — | `generate_secret()` | Generate a folder share secret. |
| `get-default-path` | — | `get_default_path()` | Get the default storage path for shared folders. |
| `get-files` | `--folder-id ID [--path PATH]` | `get_files(folder_id, path='')` | List files in the shared folder or a path within it. An empty path selects the root. |
| `get-known-hosts` | `--folder-id ID` | `get_known_hosts(folder_id)` | Get the folder's known hosts. |
| `get-link` | `--folder-name NAME --folder-id ID --permission N [--expire-days DAYS] [--clicklimit N] [--ask-approval / --no-ask-approval]` | `get_link(folder_name, folder_id, permission, expire_days=3, clicklimit=0, ask_approval=True)` | Create an HTTPS sharing link. Use permission `1` for read-write, `2` for read-only or `4` for owner. |
| `get-preferences` | `--folder-id ID` | `get_preferences(folder_id)` | Read a shared folder's preferences. |
| `get-settings` | — | `get_settings()` | Read the Web UI's folder settings. |
| `list` | `[--discovery / --no-discovery]` | `list(discovery=True)` | List shared folders. |
| `remove` | `--folder-id ID [--delete-dir / --no-delete-dir] [--from-all-devices / --no-from-all-devices]` | `remove(folder_id, delete_dir=False, from_all_devices=False)` | Remove a share. The optional flags request directory deletion or removal from all devices. |
| `rescan` | `--folder-id ID` | `rescan(folder_id)` | Rescan the folder's local files. |
| `select-file` | `--folder-id ID --path PATH [--selected / --no-selected] [--remove-from-all / --no-remove-from-all]` | `select_file(folder_id, path, selected=True, remove_from_all=False)` | Select or deselect an item for sync. `--remove-from-all` requests removal from all devices. |
| `set-known-hosts` | `--folder-id ID --known-hosts HOST` | `set_known_hosts(folder_id, known_hosts)` | Replace the folder's known-host list. |
| `set-preferences` | `--name NAME --secret SECRET --preferences JSON` | `set_preferences(name, secret, preferences)` | Set a shared folder's preferences using its name and secret. |
| `set-selective-sync` | `--folder-id ID --selective-sync VALUE [--clear-folder-contents / --no-clear-folder-contents]` | `set_selective_sync(folder_id, selective_sync, clear_folder_contents=False)` | Set selective sync. Pass `true` or `false` as the CLI value and a bool in Python. Use `--clear-folder-contents` when enabling to request clearing the folder. |

## `fs`

File system operations run on the Resilio Sync host.

| CLI command | CLI arguments | Python method | What it does |
| --- | --- | --- | --- |
| `add-dir` | `--path PATH` | `add_dir(path)` | Create a directory. |
| `get-attr` | `--path PATH` | `get_attr(path)` | Read the attributes of a file or directory. |
| `get-dir` | `--path PATH` | `get_dir(path)` | List directory contents. |

## `general`

Read or update the server and Web UI state.

| CLI command | CLI arguments | Python method | What it does |
| --- | --- | --- | --- |
| `apply-license-link` | `--link LINK` | `apply_license_link(link)` | Apply a license link. |
| `check-new-version` | — | `check_new_version()` | Check for a newer Resilio Sync version. |
| `get-advanced-settings` | — | `get_advanced_settings()` | Read advanced settings. |
| `get-app-info` | — | `get_app_info()` | Read application information. |
| `get-credentials` | — | `get_credentials()` | Read the login credential information returned by the Web UI. |
| `get-debug-mode` | — | `get_debug_mode()` | Read the debug-mode setting. |
| `get-events` | — | `get_events()` | Long-poll for events. |
| `get-history` | `[--start ID] [--length N] [--order N]` | `get_history(start=0, length=1000, order=1)` | Read history from a start ID, with a length and sort order. |
| `get-license-agreed` | — | `get_license_agreed()` | Read the features enabled by the current license. |
| `get-license-info` | — | `get_license_info()` | Read current license information. |
| `get-local-storage` | — | `get_local_storage()` | Read and decode the Web UI's local-storage JSON. |
| `get-master-folder` | — | `get_master_folder()` | Read master-folder information. |
| `get-md-local-storage` | — | `get_md_local_storage()` | Read and decode the Web UI's MD local-storage JSON. |
| `get-mf-devices` | — | `get_mf_devices()` | Read the device list reported by the Web UI. |
| `get-notifications` | — | `get_notifications()` | Read notifications. |
| `get-pause` | — | `get_pause()` | Read the server's pause state. |
| `get-pending-requests` | — | `get_pending_requests()` | List pending requests. |
| `get-proxy-settings` | — | `get_proxy_settings()` | Read the server's proxy settings. |
| `get-scheduler` | — | `get_scheduler()` | Read scheduler settings. |
| `get-settings` | — | `get_settings()` | Read general settings. |
| `get-system-info` | — | `get_system_info()` | Read system information about the server. |
| `get-user-identity` | — | `get_user_identity()` | Read the Web UI's user identity. |
| `get-user-lang` | — | `get_user_lang()` | Read the Web UI language. |
| `get-version` | — | `get_version()` | Read the server version. |
| `get-webui-context` | — | `get_webui_context()` | Read the Web UI context. |
| `set-advanced-settings` | `--settings JSON` | `set_advanced_settings(settings)` | Set the advanced settings in the supplied object. |
| `set-local-storage` | `--local-storage VALUE` | `set_local_storage(local_storage)` | Set the Web UI's local storage. Pass a serialized value as a single string. |
| `set-pause` | `[--pause / --no-pause]` | `set_pause(pause=True)` | Pause sync by default. Use `--no-pause` to resume. |
| `set-settings` | `--settings JSON` | `set_settings(settings)` | Set the general settings in the supplied object. |

## `stat`

Read statistics or report a client event.

| CLI command | CLI arguments | Python method | What it does |
| --- | --- | --- | --- |
| `get-chart-data` | `--type N --from-ts FROM --to-ts TO` | `get_chart_data(type, from_ts, to_ts)` | Read chart data for type `1` or `2` and the supplied timestamp range. |
| `get-peers-stat` | — | `get_peers_stat()` | Read statistics for all peers. |
| `get-performance-warnings` | — | `get_performance_warnings()` | Read performance warnings. |
| `get-session-stats` | — | `get_session_stats()` | Read session network usage. |
| `get-statuses` | — | `get_statuses()` | Read server-side statistics. |
| `send-stat` | `--event-name NAME --event-action ACTION [--extra JSON]` | `send_stat(event_name, event_action, extra=None)` | Report a client event with optional JSON data. |

## Python client helpers

`RslClient(url, username, password, timeout=30)` authenticates when constructed.
The request timeout is in seconds. Verified server status failures raise
`rslsync.RslRequestError` with `action` and `status` attributes.

| Method | What it does |
| --- | --- |
| `client.refresh_token()` | Refresh the authentication token and session cookie. |
| `client.make_request(action, verify=True, **params)` | Send a Web UI action with query parameters. Set `verify=False` to skip checking the response's status field. |
| `RslClient.list_commands()` | Iterate over pairs of group names and command classes. |

# mcp-kodi

[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
![Language: C](https://img.shields.io/badge/language-C-555.svg)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2.svg)](https://github.com/sponsors/laszlopere)
[![Last commit](https://img.shields.io/github/last-commit/laszlopere/mcp-kodi.svg)](https://github.com/laszlopere/mcp-kodi/commits)

An [MCP](https://modelcontextprotocol.io) server that lets an AI assistant
control a [Kodi](https://kodi.tv) media player over Kodi's JSON-RPC API. Written
in C on the GLib stack.

There is **no user-facing CLI**: you talk to the AI, the AI calls this server's
tools, and the server speaks JSON-RPC to Kodi. The C server's only interface is
MCP over stdio; the container image adds an `mcp-proxy` wrapper to expose
Streamable HTTP at `/mcp` (see Container image below).

**Where this is going.** The plan is a complete, full-featured package that lets
any MCP-compatible AI transform the entire media-player experience — not just
press buttons, but reinvent how you discover, queue, and enjoy your media. Tell
the assistant what you're in the mood for and let it run the room: build the
evening's lineup, pick up where you left off last night, adapt on the fly, and
surface things you'd never have found yourself. We're aiming for something
genuinely new — a mind-blowingly different way to live with your media player.

> **Status: early, but still remarkable (v0.2.0dev).** A growing set of
> dedicated, purpose-built tools covers transport, volume, search, queue
> management, playback history, library maintenance, Jellyfin libraries, addons,
> settings and power. The tool surface is split into a `light` profile and an
> `admin` profile (see Tool profiles below). Expect frequent releases.

---

## What it can do

Each tool targets a configured Kodi box by key (`instance`); omit it and the
configured `default` box is used (with one exception: `history` spans **all**
boxes when `instance` is omitted).

**Transport & audio**

| Tool       | What it does |
|------------|--------------|
| `play`     | Press **Play** on the remote — resume or begin playback on the target box. |
| `pause`    | Press **Pause** — pause the active player. |
| `stop`     | Press **Stop** — stop the active player **and clear the playlist it was consuming**, so no queued items linger. |
| `skipnext` | Press **Skip Next** — advance to the next track/chapter in the active playlist. |
| `skipprevious` | Press **Skip Previous** — go to the previous track/chapter (or restart the current item). |
| `volume`   | Adjust the volume by a **relative** signed step (percentage points); step `0`/omitted just reads. Never an absolute level, so the assistant can't blast or silence the box by guessing. Returns volume, mute state, and the `0`–`100` bounds. |
| `mute`     | Mute the box's audio output. |
| `unmute`   | Unmute the box's audio output. |
| `nowplaying` | Report what is playing without changing anything — also a reachability + state probe. |
| `notify`   | Show a notification toast on the box's screen — title + message, with an optional icon (`info`/`warning`/`error` or any image path/URL) and display time. Doesn't touch playback. |

**Search & discovery**

| Tool           | What it does |
|----------------|--------------|
| `searchmedia`  | Find playable **leaf files** by name across `music` / `tv-show` / `movie`, with paging (`limit`/`offset`) and a total count. Music `title` matches the **album**; the `song` arg matches a track by its **own title** library-wide (*"play Hey Jude"* needs no artist), narrowable by `artist`/`title`/`number`. For tv, `title` matches the **show**; the `episodetitle` arg finds an episode by its **own title** library-wide (narrowable by a show `title`). Movie/tv-show queries can also filter by `actor`/`director`. Resolves the library by name, so the assistant acts by title, not numeric id. Media items only — people lookups live in `contributors`. |
| `contributors` | Find or list **people** — bands, solo artists, composers, actors, directors — by optional name substring and/or `type`. Each row says where the name yields hits (`albums`/`songs`/`movies`/`tvshows`); feed the exact name back into `searchmedia` to drill. |
| `audio_and_subtitle_info` | Inspect a movie or episode's **audio tracks and subtitles before playback**, from Kodi's cached `streamdetails` — no playback. Name the item by `type`+`id` (a `searchmedia` row) or by `file`. Returns `{ file, audio:[{ index, codec, channels, language }], subtitle:[{ index, language }], video:[…] }`. **Embedded streams only** — external `.srt` sidecars and files Kodi hasn't scanned come back as empty arrays. |
| `set_audio_and_subtitle` | Switch the **audio track and/or subtitle** of the video now playing, by the `index` from `audio_and_subtitle_info`. `audio` is a stream index; `subtitle` is a stream index or `"off"` to hide subtitles. Omit an argument to leave that stream unchanged; give at least one. Video only. Returns the player-state snapshot. |

**Playback & queue**

| Tool            | What it does |
|-----------------|--------------|
| `playfile`      | Play one file by path (typically a `searchmedia` result's `file`). Kodi auto-selects the audio/video player. Works for any reachable path, in-library or not. A file missing from disk (stale library entry) is reported as an error. |
| `playfile_with_audio_and_subtitle` | Start playback of a video file by path and select its audio track and/or subtitle once it starts. Give at least one of `audio`/`subtitle`; video only. Returns the player-state snapshot. |
| `queue`         | Append an item behind the one now playing (a `searchmedia` library id `type`+`id`, or a `file` path); `next: true` inserts it right after the current item. Something must already be playing. A file missing from disk is refused. |
| `getplaylist`   | Read a queue without changing it — the active player's playlist, or a named one (`audio`/`video`/`picture`), plus the now-playing position. Read-only; an empty queue is an empty list. |
| `dropplaylists` | Empty **all** queues (audio, video, picture) in one call. The current item keeps playing — only the items queued behind it are removed. Not undoable; inspect with `getplaylist` first if the content matters. |

**Library, Jellyfin, addons & maintenance**

| Tool | What it does |
|------|--------------|
| `library_scan` | Scan the video and audio libraries for new items (`light`). |
| `jellyfin_library_sync` | Sync one Jellyfin library into Kodi by its 32-hex library id (`light`). |
| `jellyfin_refresh_boxsets` | Refresh the Jellyfin addon's boxsets. Global addon operation; takes no library id (`light`). |
| `jellyfin_library_repair` | Repair one Jellyfin library by removing and re-adding it (`admin`). |
| `jellyfin_library_remove` | Remove one Jellyfin library from Kodi (`admin`). |
| `library_clean` | Remove library items whose files no longer exist (`admin`). |
| `library_remove_item` | Remove one movie, episode, tvshow or musicvideo by Kodi id (`admin`). |
| `addons_list` | List installed addons or return the details of one addon (`admin`). |
| `addon_set_enabled` | Enable or disable one addon (`admin`). |
| `addon_execute` | Execute one addon with an optional params string (`admin`). |
| `settings_get` | Read one setting by id or list all settings at the expert level (`admin`). |
| `settings_set` | Change one setting's value (`admin`). |
| `system_power` | Reboot, shutdown, suspend, hibernate or quit Kodi (`admin`). |

**Bookkeeping**

| Tool        | What it does |
|-------------|--------------|
| `history`   | List recently played items from the **local** playback log, written as a side effect of every playback-affecting call. Optional ISO-8601 `since`/`until` window plus app-side filters — `media`, `kind`, `artist`, free-text `match`, exact `id` — all AND-combined, with `limit`/`offset`/`order` paging and a `count`-only mode. Reads only the local log — no Kodi call, so it works even when no box is reachable. Omitted `instance` returns **all** boxes. |
| `instances` | Read or modify the server's own instance config (`get`/`set`/`remove`). Makes no Kodi call; never returns stored passwords. Also reports the server's build ID (`build`), the same one shown in `serverInfo.version` and the session instructions, so an assistant can spot a stale binary. Available in the `admin` profile. |

Most action tools return a small player-state snapshot, `{ "state":
"playing"|"paused"|"stopped", "type", "time", "totaltime", "progress",
"nowplaying": { "media", "id", "file", "label", "title", … } }`, keeping the
player status (`state`/`type`/`time`/`totaltime` plus a legible `progress` clause
like `"15:38 / 46:40 (33%)"`) at the top and nesting the loaded media under
`nowplaying`, with its per-media fields where they apply (`artist`, `album`,
`track`, `showtitle`, `season`, `episode`), so the assistant always sees the
effect of its action. This covers `play`/`pause`/`stop`/`skipnext`/
`skipprevious`, `playfile`, `queue`, `dropplaylists`, `nowplaying`,
`set_audio_and_subtitle` and `playfile_with_audio_and_subtitle`; the two
subtitle/audio tools add a top-level `audio`/`subtitle` summary. The audio tools
`volume`/`mute`/`unmute` return `{ "muted", "volume" }` (`volume` also adds the
`min`/`max` bounds), and `notify` returns its confirmation echo. The read tools
(`searchmedia`, `contributors`, `getplaylist`, `history`) return their own paged
result envelopes, `audio_and_subtitle_info` returns the stream-details envelope,
and `addons_list` and `settings_get` return data envelopes, `{ "total",
"addons": [ … ] }` and `{ "total", "settings": [ … ] }`. The mutation tools in
the library, Jellyfin, addon, settings and power groups return a small
acknowledgement object stating what was done, such as `{ "video", "audio" }`,
`{ "library_id", "mode" }`, `{ "id", "value" }` or `{ "action" }`, described
inline in each tool's description and output schema.

Every offered tool declares these shapes as an MCP `outputSchema`
(spec revision 2025-06-18) and mirrors each successful result as
`structuredContent` alongside the JSON text block, so schema-aware clients
can validate and consume results without parsing. Each description also
states the result shape inline, which is the channel every client shows the
model.

## Tool profiles

`MCP_KODI_PROFILE` selects the tool surface at startup. The value is `light`
(default) or `admin`, matched case-insensitively; any other value fails startup
with an error naming the variable. A tool outside the active profile is omitted
from `tools/list`, and a call to it returns a clean tool error naming the
profile before any Kodi request.

`light` (23 tools): `play`, `pause`, `stop`, `skipnext`, `skipprevious`,
`mute`, `unmute`, `volume`, `nowplaying`, `notify`, `searchmedia`,
`contributors`, `audio_and_subtitle_info`, `set_audio_and_subtitle`,
`playfile`, `queue`, `getplaylist`, `dropplaylists`,
`playfile_with_audio_and_subtitle`, `history`, `library_scan`,
`jellyfin_library_sync`, `jellyfin_refresh_boxsets`.

`admin` (34 tools): all 23 `light` tools plus `instances`, `library_clean`,
`library_remove_item`, `jellyfin_library_repair`, `jellyfin_library_remove`,
`addons_list`, `addon_set_enabled`, `addon_execute`, `settings_get`,
`settings_set`, `system_power`.

The library, Jellyfin, addon, settings and power tools in the table above are
new in this fork. The `rpc` escape hatch is offered by no profile: it is absent
from `tools/list` under both profiles and a call to it is refused with a profile
error. The legacy `allow_rpc` instance field is still accepted, serialised and
reported by `instances get` for config compatibility, but it no longer enables
any tool.

See the full Kodi method surface in
[docs/kodi-jsonrpc-catalog.md](docs/kodi-jsonrpc-catalog.md).

---

## Configuration

### Set up Kodi for remote control

Before mcp-kodi can reach a box, that Kodi has to allow remote control. In Kodi,
open **Settings → Services → Control** and turn on **Allow remote control via
HTTP**, then set a **username and password** right there. Those same credentials
go into this server's config as `auth`, in `user:pass` form.

mcp-kodi speaks **HTTPS**, so for normal use you put a small reverse proxy in
front of Kodi's plain-HTTP control port. [Caddy](https://caddyserver.com) with
`tls internal` is the easy choice: it terminates HTTPS and forwards to Kodi on
`localhost`. Point the instance's `host` at the proxy and set `insecure: true`
to accept its self-signed certificate. The full step-by-step walkthrough — the
exact Kodi menus, installing Caddy, and the Caddyfile — is in
[docs/kodi-server-setup.md](docs/kodi-server-setup.md).

Most Kodi players already sit on a home LAN behind a router/firewall and are not
exposed to the internet, so turning on the HTTP control interface there is
generally safe. The login/password and the HTTPS proxy add defence in depth —
just keep the proxy on a trusted network and don't forward its port to the open
internet.

### Registering a Kodi instance

There are two ways to add a box. The simplest is to **let the AI do it**: once
the MCP server is loaded, just tell the assistant about your Kodi — its address
and login — and it registers the instance for you through the `instances` tool
(`set`), writing the entry into the config file. The `instances` tool requires
the `admin` profile: `light`, the default, cannot do setup, so start the server
with `MCP_KODI_PROFILE=admin` for this step.

You can also **do it by hand**, by editing `config.json` directly. Hand-editing
avoids handing the password to the assistant:

- **The password.** `auth` is write-only: the `instances` tool can write
  credentials through `set`, but it never returns a stored password (it reports
  only `has_auth`). If you would rather the assistant never see the password at
  all, type it into the file yourself.

### The config file

The server reads `${XDG_CONFIG_HOME:-~/.config}/mcp-kodi/config.json`. It holds a
map of named Kodi instances and names one `default`:

```json
{
  "version": 2,
  "default": "hall",
  "instances": {
    "hall":    { "name": "Living Room TV", "host": "hall.example.local:8443", "auth": "kodi:<password>", "scheme": "https", "insecure": true },
    "bedroom": { "name": "Bedroom",        "host": "bedroom.example.local:8443", "auth": "kodi:<password>", "scheme": "https", "insecure": true }
  }
}
```

| Field       | Meaning |
|-------------|---------|
| instance *key* | The short id every tool references (`hall`, `bedroom`, …). |
| `default`   | The key used when a tool omits `instance`. |
| `name`      | Optional human-readable label, surfaced in the tool schema. |
| `host`      | `host[:port]` of the box (or the proxy in front of it). |
| `auth`      | HTTP Basic credentials as `user:pass`. Write-only — never returned by `instances get`. |
| `scheme`    | `http` or `https` (default `https`). |
| `insecure`  | `true` accepts a self-signed cert — the JSON equivalent of `curl -k`. |
| `allow_rpc` | Legacy boolean, accepted and preserved when present. Reported by `instances get` but has no effect: the `rpc` tool is not offered in any profile. |

The file is created `0600` in a `0700` directory (it holds passwords) and is
written back atomically when the `instances` tool changes it.

**No config file?** A single box can be defined entirely from the environment.
With `KODI_HOST` set, the server replaces the configured instances with one
synthetic instance named `env` (made the default) built from `KODI_HOST`,
`KODI_AUTH`, `KODI_SCHEME`, and `-k` in `KODI_CURL_OPTS` (→ `insecure`). When
`KODI_HOST` is set and the other Kodi variables are absent, the new `env`
instance inherits the former default's `auth`, `scheme` and `insecure`
settings; `allow_rpc` is never inherited. Without `KODI_HOST`, `KODI_AUTH`,
`KODI_SCHEME` and `KODI_CURL_OPTS` adjust the default instance in place,
creating one named `default` when no file was loaded.
`MCP_KODI_PROFILE` selects the tool profile (`light` or `admin`, matched
case-insensitively; see Tool profiles). With neither a file nor env, the server
starts with an empty config rather than exiting; tool calls then fail with a
clear no-instance error until you configure one.

A legacy `version: 1` flat file (single top-level `host`/`auth`/…) is read as one
instance named `default` and rewritten in the `version: 2` shape on the next save.

> **Note:** config is read **once at startup**. After hand-editing `config.json`
> (for example to change `auth`), restart the server so it re-reads the file.

---

## Registering with an MCP client

### Claude Code

```sh
# user scope makes the tools available in every project
claude mcp add --scope user kodi -- /path/to/mcp-kodi/src/mcp-kodi
```

### Claude Desktop / other MCP clients

Add a stdio server entry pointing at the binary:

```json
{
  "mcpServers": {
    "kodi": {
      "command": "/path/to/mcp-kodi/src/mcp-kodi"
    }
  }
}
```

Once registered, ask your assistant things like *"what's the player doing in the
living room?"* (`nowplaying`), *"find Pink Floyd's Animals and play it"* (`searchmedia` →
`playfile`), or *"mute the bedroom"* (`mute`).

---

## Container image

The `Dockerfile` builds a runtime image with `/app/src/mcp-kodi` and the Python
`mcp-proxy` package (`mcp-proxy==0.15.4`). The C server itself is stdio-only,
and the Dockerfile's default command runs it directly as a stdio server.
Streamable HTTP requires the `mcp-proxy` command shown below or another command
override; the wrapper exposes the server at `/mcp`. The image runs as uid 1000
with `/bin/sh`.

The deployment runs the image with these commands; the light profile listens on
port 8080 and the admin profile on port 8081 with its own `--allowed-host`:

```sh
sh -c 'export KODI_AUTH="$KODI_USER:$KODI_PASSWORD"; exec mcp-proxy --pass-environment --host=0.0.0.0 --port 8080 --allowed-host kodi-mcp-light.servarr.svc.cluster.local:8080 -- /app/src/mcp-kodi'
sh -c 'export MCP_KODI_PROFILE=admin; export KODI_AUTH="$KODI_USER:$KODI_PASSWORD"; exec mcp-proxy --pass-environment --host=0.0.0.0 --port 8081 --allowed-host kodi-mcp-admin.servarr.svc.cluster.local:8081 -- /app/src/mcp-kodi'
```

The single quotes matter: `$KODI_USER` and `$KODI_PASSWORD` expand inside the
container shell, not in the invoking shell. `KODI_USER` and `KODI_PASSWORD` are
deployment-supplied values the command combines into `KODI_AUTH`; the server
itself reads `KODI_AUTH`, not those two helper variables. The server default
profile is `light`, so the admin example sets `MCP_KODI_PROFILE=admin`
explicitly. `--pass-environment` is required so `MCP_KODI_PROFILE`, `KODI_HOST`,
`KODI_AUTH`, `KODI_SCHEME` and `KODI_CURL_OPTS` reach the mcp-kodi child process.

**Network boundary and authentication.** `--allowed-host` only checks the HTTP
`Host` header; it is not authentication. The `mcp-proxy` commands shown above
configure no authentication, so any client with network access to the bound port
can invoke every tool of the active profile, including mutating and admin
operations. `mcp-proxy` 0.15.4 can require a bearer token: pass
`--auth-bearer-token <token>` or set `MCP_PROXY_AUTH_TOKEN` to the token in the
container environment. Whether or not a bearer token is used, keep the port on a
private network boundary (for example a cluster-internal Service not exposed
outside the cluster, restricted with Kubernetes NetworkPolicy or an equivalent
firewall). If the port must be reachable beyond that boundary, put an
authenticating reverse proxy in front of it or require clients to authenticate
there.

| Variable | Example | Meaning |
|----------|---------|---------|
| `MCP_KODI_PROFILE` | `light` or `admin` | Tool profile (default `light`). |
| `KODI_HOST` | `10.237.100.82:8080` | Kodi JSON-RPC host and port. |
| `KODI_SCHEME` | `http` | URL scheme for Kodi. |
| `KODI_AUTH` | `user:password` | Kodi HTTP Basic credentials. |
| `KODI_USER` | `kodi` | Deployment helper used by the example command to form `KODI_AUTH`; not read by the server. |
| `KODI_PASSWORD` | `secret` | Deployment helper used by the example command to form `KODI_AUTH`; not read by the server. |
| `KODI_CURL_OPTS` | `-k` | Curl-style options string; `-k` or `--insecure` sets `insecure` (accepts a self-signed cert). |

The CI workflow (`.github/workflows/ci.yml`) builds the server and runs the unit
tests and functional suite on pull requests, pushes to `main` and manual
dispatch. The functional suite skips when no live Kodi is reachable, so CI does
not exercise a live Kodi. The image workflow (`.github/workflows/image.yml`) is
separate: it builds the Docker image on pull requests, pushes to `main` and
manual dispatch,
and publishes `registry.grego.pt/mcp-kodi:latest` only on a push to `main` when
the repository variable `REGISTRY_PUSH` is `true`. Set the repository secrets
`REGISTRY_USERNAME` and `REGISTRY_PASSWORD` for `registry.grego.pt`.

---

## Security notes

- `config.json` stores Kodi passwords in plaintext, mode `0600`. Protect it like
  any other credential file.
- `insecure: true` disables TLS certificate verification for that box. It is the
  right choice behind Caddy's `tls internal` self-signed cert, but means the
  connection is encrypted, not authenticated against a CA — keep the proxy on a
  trusted network.
- The `admin` profile includes destructive tools: `library_clean`,
  `library_remove_item`, `jellyfin_library_repair`, `jellyfin_library_remove`,
  `addon_execute`, `addon_set_enabled`, `settings_set`, `system_power` and
  `instances` (which can overwrite or remove configured boxes). Run the `light`
  profile for everyday control and grant the `admin` profile only where those
  operations are intended.
- The `light` profile is not read-only: it includes mutating playback and
  library operations such as `stop`, `dropplaylists`, `playfile`,
  `set_audio_and_subtitle`, `playfile_with_audio_and_subtitle`, `library_scan`,
  `jellyfin_library_sync` and `jellyfin_refresh_boxsets`. Treat any client that
  can call the server as able to change the player and library state.

---

## License

Copyright © 2026 Laszlo Pere &lt;laszlopere@gmail.com&gt;. An independent,
clean-room implementation.

Free software, licensed under the **GNU General Public License v3.0**. You may
redistribute and/or modify it under those terms; it comes with no warranty. See
[LICENSE](LICENSE) for the full text.

---

## Support this project

If this project is useful to you, please consider supporting it through
[GitHub Sponsors](https://github.com/sponsors/laszlopere). Every bit of support
keeps it alive — funding the time to ship the frequent releases this is built
on, and to chase the full vision.

And if you're still on the fence: ask your Claude whether this project is good
for you — and if it recommends it (as most Claude do), support it by becoming a
sponsor.

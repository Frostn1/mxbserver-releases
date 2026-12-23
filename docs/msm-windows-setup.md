# MXB Server on Windows with MXB Servers (MSM)

For mxbserver 0.1.6 and MXB Servers (MSM) 0.8.0 on Windows 10/11. Both downloads are on the
[mxbserver-releases](https://github.com/Frostn1/mxbserver-releases/releases) page.

## 1. Folder layout

Keep everything for one server in one folder, for example `C:\MXBServer`:

```text
C:\MXBServer\
  mxbserver.exe          the server (mxbserver-x86_64-pc-windows-msvc.exe, renamed)
  mxbserver.toml         its config
  admin-tokens.toml      admin token digests (MSM makes it, or you do: see 4)
  start.bat              optional (see 2)
  tracks\                track .pkz files
  logs\mxbserver.log     server output; MSM's Logs tab reads this file
  backups\               MSM copies a file here before it changes it
```

Make the `logs` folder (the `start.bat` below makes it). When MSM restarts the server, it writes
the output to `logs\mxbserver.log`. Without the folder, MSM 0.8.0 stops the server, can't start
it again (`os error 3`) and leaves it stopped.

Relative paths in `mxbserver.toml` (the track package, `tokens_file`) are read from the folder
the config is in.

## 2. Start the server

MSM has no Start button for a server on this PC. You start the server, and MSM finds it from
its command line and its observe port. Always start it with `--config`:

```powershell
cd C:\MXBServer
.\mxbserver.exe --config mxbserver.toml
```

### With a BAT file

Put this `start.bat` in the server folder and double-click it:

```bat
@echo off
cd /d %~dp0
if not exist logs mkdir logs
call :run >> logs\mxbserver.log 2>&1
exit /b
:run
.\mxbserver.exe --config mxbserver.toml
```

The server's output goes to `logs\mxbserver.log`, so MSM's Logs tab shows it. The window stays
empty while the server runs.

To stop the server, stop the process on its observe port. The BAT and its window end with it:

```powershell
Get-NetTCPConnection -LocalPort 9809 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess }
```

When you pick the BAT with **Pick how you start it** (4), MSM reads it: it takes the first line that runs an `.exe` with `--config`, and runs that
line itself when it restarts the server. So in the BAT, do not:

- Put quotes around `%~dp0` in the `cd` line. With `cd /d "%~dp0"`, MSM looks in the wrong
  folder and says "MSM couldn't find the config your server uses".
- Put `>>` or `2>&1` on the server line itself. MSM passes them to the server, which stops
  with `unknown argument '>>'`. Use the `call :run` form above.
- Use a restart loop (`:loop` ... `goto loop`). When MSM restarts the server, the loop starts a
  second copy, and one of the two fails with `os error 10048`, again every few seconds.
- Put `--observe`, `--admin` or `--listen` on the server line. MSM reads the ports from
  `mxbserver.toml`. Set them there.
- Write `mxbserver.exe` without `.\`. Some PCs don't run programs from the current folder by
  name only.

## 3. Config and ports

A working `mxbserver.toml`:

```toml
[server]
name = "My MX Server"
listen = "0.0.0.0:54210"
observe = "127.0.0.1:9809"

[track]
package = "tracks/Scherer CT.pkz"

[admin]
listen = "127.0.0.1:9810"
tokens_file = "admin-tokens.toml"
```

| Port | Setting | What it is |
| --- | --- | --- |
| Game, UDP 54210 | `[server] listen` | Riders join here. This is the one to open in the firewall and forward in the router. |
| Observe, TCP 9809 | `[server] observe` | Read-only status (`/readyz`, `/status`, `/metrics`). MSM reads status here and finds the server by it. Keep it on `127.0.0.1`. |
| Admin, TCP 9810 | `[admin] listen` | The admin API, with a token: riders, kick, bans, sessions, config reload. Keep it on `127.0.0.1`. |

The server doesn't start with an `[admin]` section whose tokens file is missing
(`admin-tokens.toml: The system cannot find the file specified. (os error 2)`). So either leave
`[admin]` out and let MSM add it (4), or make the tokens file by hand (4) before you add it.

Each port must be different. The server refuses an observe or admin address that isn't
`127.0.0.1` unless you allow it, and MSM 0.8.0 can't find a server whose observe port isn't on
`127.0.0.1` (see 6).

## 4. Admin access

### Let MSM do it

1. Start the server (2) with a config that has no `[admin]` section yet.
2. In MSM, press **Add server**, then **This PC**. MSM finds the server (pick yours if it lists
   several), adds its own token to `admin-tokens.toml` and an `[admin]` section to the config
   (`listen = "127.0.0.1:9810"`, or 9811 if the observe port is 9810, and
   `tokens_file = "admin-tokens.toml"`). A working `[admin]` section is kept as it is. A copy
   of each file goes to `backups\`.
3. MSM says "Restart your server once, MSM connects when it's back." Stop the server (2) and
   start it again. MSM then says "Your server is back and MSM is connected."

If the server's panel shows **Pick how you start it**, you can press it and choose `start.bat`
or `mxbserver.exe`. From then on MSM restarts the server itself when it needs to. It runs the
server line from the BAT directly and adds the output to `logs\mxbserver.log`.

### Make the token by hand

Do this when MSM's **Set up admin access** fails (see 6), or if you want to do it yourself.
Stop the server first. In PowerShell, in the server folder:

```powershell
cd C:\MXBServer
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$secret = -join ($bytes | ForEach-Object { $_.ToString('x2') })
$hash = [Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::ASCII.GetBytes($secret))
$digest = -join ($hash | ForEach-Object { $_.ToString('x2') })
Set-Content -Path admin-tokens.toml -Encoding Ascii -Value "[[token]]`nid = `"msm`"`nscope = `"control`"`nsha256 = `"$digest`""
$token = "msm.$secret"
$token
```

The last line prints the token. It is shown only here; the file keeps only its SHA-256 digest.
`Set-Content` replaces the whole file.

- Where: next to `mxbserver.toml`, named as `tokens_file` says (`admin-tokens.toml`).
- Format: one `[[token]]` block per token, with `id` (letters, digits, `_`, `-`), `scope`
  (`control` for MSM, `read` only lists riders) and `sha256` (64 hex characters: the digest of
  the part after the dot). The token you paste is `id.secret`.
- Encoding: UTF-8 or ASCII. Don't make it with `>` or `Out-File` in Windows PowerShell 5.1:
  that writes UTF-16 and the server stops with `stream did not contain valid UTF-8`.
- Permissions: the file holds no secret, but you can limit it to your account, SYSTEM and
  Administrators:

  ```powershell
  $me = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
  icacls admin-tokens.toml /inheritance:r /grant:r "*${me}:(M)" "*S-1-5-18:(F)" "*S-1-5-32-544:(F)"
  ```

  MSM's **Set up admin access** writes a new file, which gets the folder's normal permissions.
  Run the `icacls` line again after it.

`mxbserver.exe admin token new --id msm --scope control` prints the same token and block; you
can paste the block into the file yourself instead.

Then start the server again. In MSM, open the server and press **I have a token already** (or
the server's **...** menu, **Edit**). Paste the token under **Admin token**, put the `[admin]`
port (9810) in **Admin port**, and press **Save**. MSM says "Admin token saved, and it works."
and keeps the token in Windows Credential Manager. Without the admin port it saves the token
but doesn't use it.

## 5. Check that it works

In PowerShell:

```powershell
(Invoke-WebRequest http://127.0.0.1:9809/readyz -UseBasicParsing).StatusCode
Get-NetTCPConnection -LocalPort 9809,9810 -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess
$env:MXBSERVER_ADMIN_TOKEN = $token
.\mxbserver.exe admin --server 127.0.0.1:9810 server
```

- The first line prints `200`.
- The second shows `127.0.0.1` on 9809 and 9810, both with the same process id (the server).
- The third prints the server's settings as JSON. `401 a valid bearer token is required`
  means the token doesn't match the file, or the server wasn't restarted after the file
  changed.

In MSM, the server shows **Online** and the Status tab shows the track and session.

## 6. Common errors

**"the observe port is served by pid None, not the new server (1234)"**, after "The server
didn't restart with the new token:" or "The server didn't come back with the new settings",
and in `logs\mxbserver.log` twice: `cannot start observability listener on ...:9809: ... (os error 10048)`

MSM tried to restart the server but couldn't find the running one. So it didn't stop it,
started a second copy beside it, and that copy found the port taken (10048). The old server
is still running, and MSM put its files back as they were. MSM 0.8.0 finds the server in
`netstat` output on `127.0.0.1:<observe port>`. It can't find it when:

- the observe port isn't on `127.0.0.1` (for example `0.0.0.0:9809`). Set
  `observe = "127.0.0.1:9809"`.
- Windows isn't in English. MSM 0.8.0 looks for the English word `LISTENING` in `netstat`,
  and a Windows in another language prints another word (German: `ABHÖREN`). On such a PC MSM can't restart the
  server: make the token by hand (4), restart the server yourself and paste the token.

The same cause gives "MSM can't see your server running, so it can't tell which config it
uses", and with the BAT above also `logs\mxbserver.log: The process cannot access the file
because it is being used by another process. (os error 32)`.

**"os error 10048"** on its own

Another program already uses that port, nearly always a second copy of mxbserver (a BAT run
twice, a restart loop, a copy MSM started). Find it:

```powershell
Get-NetTCPConnection -LocalPort 9809 -State Listen | ForEach-Object { Get-Process -Id $_.OwningProcess }
```

Stop the extra copy, or give this server other ports.

**Other messages**

| Message | What to do |
| --- | --- |
| `MSM couldn't find the config your server uses (C:\MXBServer"\mxbserver.toml)` | Remove the quotes from `cd /d "%~dp0"` in the BAT. |
| `unknown argument '>>'` | Move the redirect off the server line (see the BAT in 2). |
| `stream did not contain valid UTF-8` | The file is UTF-16. Save it again as UTF-8. |
| "Admin token saved, but it didn't work" | The token doesn't match `admin-tokens.toml`, or the server wasn't restarted after the file changed. |
| "The server is rate-limiting the admin API; try again in a few seconds." | Too many tries with a wrong token. Wait a few seconds; MSM retries by itself. |
| `the admin and observe listeners must use different ports` | Give `[admin] listen` its own port. |
| `admin listener 0.0.0.0:9810 is not loopback` / `observe listener 0.0.0.0:9809 is not loopback` | Use `127.0.0.1`. |
| `the admin listener needs admin.tokens_file or --admin-tokens` | Add `tokens_file = "admin-tokens.toml"` under `[admin]`. |
| `logs\mxbserver.log: The system cannot find the path specified. (os error 3)` | MSM stopped the server and couldn't start it. Make the `logs` folder and start the server again. |
| `the old server (pid 1234) did not stop` | MSM isn't allowed to stop the server, usually because the server runs as administrator and MSM doesn't. Start both the same way. |
| `admin-tokens.toml: The system cannot find the file specified. (os error 2)` | Make the tokens file (4), or take `[admin]` out and let MSM add both. |
| `native mode requires track.package or --track-package` | Add a `[track]` section with `package`. |

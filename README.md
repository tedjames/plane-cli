# plane-cli

A small command-line tool for a self-hosted [Plane](https://plane.so) that sits behind [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/). It calls [Plane's REST API](https://developers.plane.so/api-reference/introduction) as you, with your own API key. One Python file, no Python packages.

Not affiliated with Plane or Cloudflare.

## Before you start

You need a Mac with [Homebrew](https://brew.sh), or a PC with Windows 10 or 11. Ask whoever runs your Plane for:

- **The Plane address**, such as `https://plane.example.com`
- **The workspace name**: the word after the address when Plane is open in your browser. In `https://plane.example.com/my-team/projects/` it is `my-team`.
- **A Plane account**, and your email on the list allowed through Cloudflare Access

Check that you can open Plane in your browser before you go on.

## Set up on a Mac

**1. Install what it needs.**

```bash
brew install cloudflared python git
```

**2. Download the tool.**

```bash
git clone https://github.com/tedjames/plane-cli.git
cd plane-cli
```

**3. Make `plane` work from any folder.** Keep the downloaded folder where it is afterwards.

```bash
ln -s "$PWD/plane" "$(brew --prefix)/bin/plane"
```

**4. Create your own API token.** In Plane, open **Profile Settings > Personal Access Tokens** and add a token. Give it an expiry date, and copy it now. Do not share it or use someone else's: cards you create appear under the token's owner.

**5. Run setup.**

```bash
plane setup
```

Then see [what setup asks for](#what-setup-asks-for).

## Set up on Windows

Use PowerShell for every step.

**1. Install what it needs.** Skip any you already have. Windows may ask for administrator approval. Then close PowerShell and open it again.

```powershell
winget install --id Cloudflare.cloudflared -e --source winget
winget install --id Python.Python.3.13 -e --source winget
winget install --id Git.Git -e --source winget
```

**2. Download the tool.**

```powershell
git clone https://github.com/tedjames/plane-cli.git
cd plane-cli
```

**3. Make `plane` work from any folder.** Keep the downloaded folder where it is afterwards.

```powershell
Set-Content "$env:LOCALAPPDATA\Microsoft\WindowsApps\plane.cmd" "@py -3 `"$PWD\plane`" %*"
```

**4. Create your own API token**, as in step 4 for the Mac.

**5. Run setup.**

```powershell
plane setup
```

## What setup asks for

1. Your Plane address
2. Your workspace name
3. The Cloudflare sign-in, which opens in your browser
4. Your token. Nothing shows as you paste it. On a Mac it asks for it twice. On Windows, right click to paste if Ctrl+V does not work.

It worked if the last line reads `Signed in to Plane as ...`. You can check again at any time with `plane whoami`.

## Use

```bash
plane projects
plane states "My project"
plane cards "My project" --state Backlog
plane add "My project" "Card title" --state Backlog --description "More detail" --priority high
plane api GET "/api/v1/workspaces/{ws}/projects/"
```

`add` uses the Backlog column unless you name another. Run `plane --help` for everything. When the Cloudflare login expires, run `plane login`.

## If something goes wrong

| Message | What to do |
|---|---|
| `command not found: plane`, or `plane` is not recognized | Repeat step 3 from inside the `plane-cli` folder, then open a new terminal window. |
| `py` is not recognized (Windows) | Install Python as in step 1, then open a new PowerShell window. |
| `cloudflared is not installed` | Repeat step 1. |
| `No Cloudflare login on this computer, or it has expired` or `Cloudflare wants a new login` | Run `plane login`. |
| `Plane refused the API key` | The token is wrong, expired or revoked. Make a new one, then run `plane setup`. |
| `Plane is not set up on this computer` | Run `plane setup`. |

To update, run `git pull` inside the `plane-cli` folder.

## Where your credentials live

- The API key is in the macOS Keychain, or Windows Credential Manager. It is never written to a file, printed, or passed on a command line.
- `cloudflared` keeps the Cloudflare login in its own folder, `~/.cloudflared` on a Mac.
- `~/.config/plane-local/config.json` holds only the address and workspace name.
- Programs running under your account on the computer can use the saved key and login.
- The tool never follows redirects, so the key is not sent on to another address.

`plane logout` deletes the key from the computer. Revoke the token in Plane as well.

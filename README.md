# plane-cli

A small command-line tool for a self-hosted [Plane](https://plane.so) that sits behind [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/). It calls [Plane's REST API](https://developers.plane.so/api-reference/introduction) as you, with your own API key. One Python file, no Python packages.

Not affiliated with Plane or Cloudflare.

## Before you start

You need a Mac with [Homebrew](https://brew.sh). Ask whoever runs your Plane for:

- **The Plane address**, such as `https://plane.example.com`
- **The workspace name**: the word after the address when Plane is open in your browser. In `https://plane.example.com/my-team/projects/` it is `my-team`.
- **A Plane account**, and your email on the list allowed through Cloudflare Access

Check that you can open Plane in your browser before you go on.

## Set up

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

It asks for four things:

1. Your Plane address
2. Your workspace name
3. The Cloudflare sign-in, which opens in your browser
4. Your token. Nothing shows as you paste it, and it asks for it twice.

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
| `command not found: plane` | Repeat step 3 from inside the `plane-cli` folder, then open a new Terminal window. |
| `cloudflared is not installed` | Run `brew install cloudflared`. |
| `No Cloudflare login on this Mac, or it has expired` or `Cloudflare wants a new login` | Run `plane login`. |
| `Plane refused the API key` | The token is wrong, expired or revoked. Make a new one, then run `plane setup`. |
| `Plane is not set up on this Mac` | Run `plane setup`. |

To update, run `git pull` inside the `plane-cli` folder.

## Where your credentials live

- The API key is in the macOS Keychain. It is never written to a file, printed, or passed on a command line.
- `cloudflared` keeps the Cloudflare login in `~/.cloudflared`.
- `~/.config/plane-local/config.json` holds only the address and workspace name.
- Programs running under your Mac account can use the saved key and login.
- The tool never follows redirects, so the key is not sent on to another address.

`plane logout` deletes the key from the Mac. Revoke the token in Plane as well.

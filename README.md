# plane-cli

A small command-line tool for a self-hosted [Plane](https://plane.so) that sits behind [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/). It calls [Plane's REST API](https://developers.plane.so/api-reference/introduction) as you, with your own API key. One Python file, no Python packages.

Not affiliated with Plane or Cloudflare.

## You need

- A Mac with Python 3 and `cloudflared` (`brew install cloudflared`)
- An account on your Plane, and permission to sign in through its Cloudflare Access page
- Your own token, from Plane > Profile Settings > Personal Access Tokens. Give it an expiry date.

## Set up

```bash
./plane setup
```

It asks for your Plane address and workspace, opens the Cloudflare sign-in, then asks for your token.

## Use

```bash
./plane projects
./plane states "My project"
./plane cards "My project" --state Backlog
./plane add "My project" "Card title" --state Backlog --description "More detail" --priority high
./plane api GET "/api/v1/workspaces/{ws}/projects/"
```

`add` uses the Backlog column unless you name another. Run `./plane --help` for everything. When the Cloudflare login expires, run `./plane login`.

## Where your credentials live

- The API key is in the macOS Keychain. It is never written to a file, printed, or passed on a command line.
- `cloudflared` keeps the Cloudflare login in `~/.cloudflared`.
- `~/.config/plane-local/config.json` holds only the address and workspace name.
- Programs running under your Mac account can use the saved key and login.
- The tool never follows redirects, so the key is not sent on to another address.

`./plane logout` deletes the key from the Mac. Revoke the token in Plane as well.

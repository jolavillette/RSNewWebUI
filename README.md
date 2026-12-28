# RetroShare Web Interface

The browser interface of RetroShare: chats, mail, files, forums, channels and
boards of your node, from any modern browser. It talks to the node through its
JSON API, on your own computer or on a server without a screen.

This repository is a fork of [RetroShare/RSNewWebUI](https://github.com/RetroShare/RSNewWebUI).
Its branch `combo` is the web interface of
[RetroShare Bleeding Edge](https://github.com/jolavillette/RetroShare): its
packages already contain it, there is nothing to install.

## Branches

| Branch | Content |
|---|---|
| `combo` | the web interface of Bleeding Edge: `master` with our branches merged, rebuilt at each update |
| `fix/...`, `feature/...` | one branch per change |
| `master` | the commit `combo` starts from |

## Pages

- **Home**: your RetroShare ID, to give to a friend.
- **Network**: your friends and their nodes.
- **People**: identities and contacts.
- **Chat**: chat rooms and private chats.
- **Mail**, **Files**, **Channels**, **Forums**, **Boards**.
- **Statistics** and **Config**: how the node runs, its settings.

Light and dark themes, on a computer or a phone.

## Use it

### With the desktop application

1. In **Preferences > JSON API**, enable **RetroShare JSON API Server**.
2. In **Preferences > Web Interface**, enable the web interface, choose a
   password and click **Apply**.
3. Open <http://localhost:9092/index.html> and log in with that password.

If you changed the port of the JSON API, use yours instead of `9092`.

### With a node on a server

On the server:

    retroshare-service -U list -W

It asks for a password for the web interface, then lists the profiles: pick
one, or type `c` to create a new one. `retroshare-service --help` gives the other
options.

The web interface only listens on the server itself. From your computer, open a
tunnel, keep it running, and use the same address as above:

    ssh -L 9092:localhost:9092 -N login@server

## Build

You need git and Node.js 24 or newer, with npm:

    git clone -b combo https://github.com/jolavillette/RSNewWebUI.git
    cd RSNewWebUI/webui-src
    npm ci
    npm run build

The result is the folder `webui/`, at the root of the repository. To try it, put
its path in **Preferences > Web Interface > Web interface directory**, click
**Apply** and reload the page.

A build of RetroShare makes the web interface by itself, without Node.js: see
[its guide](https://github.com/jolavillette/RetroShare/blob/bleeding-edge/BUILD-cmake.md).

## Change it

The JavaScript is in `webui-src/app/`, the styles in `webui-src/app/scss/`.
Never edit `webui/` or `webui-src/styles.css`: the build writes them. Commit
`styles.css` with the SCSS change it comes from.

Before you send a change, run in `webui-src/`:

    npm run build
    npm run lint

[docs/design-system.md](docs/design-system.md) describes the colors, the controls
and the themes.

## Credits

The web interface is the work of the RetroShare contributors, [defnax](https://github.com/defnax) and [zelfroster](https://github.com/zelfroster)
among the first. The CMake script that builds it without Node.js is the work of
[David Bears](https://github.com/dbear496).

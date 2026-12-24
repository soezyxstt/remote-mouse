# remote-mouse

Control a Windows PC from a phone. A web app (PWA) sends input over the local network to a Rust server running on the PC.

## Features

- Trackpad with gestures, and a keyboard
- Media, presentation, and system controls
- Window management
- Clipboard and file companion
- Custom control panels
- Device pairing

## Structure

- `apps/pwa`: the remote that runs on the phone
- `apps/desktop`: the desktop interface
- `crates/remote-core`: server, pairing, permissions, and action dispatch
- `crates/platform-windows`: Windows input and system integration
- `crates/remote-protocol` and `packages/protocol`: the shared protocol in Rust and TypeScript

## Development

Requires Node.js 20 or later and a stable Rust toolchain.

```bash
npm ci
npm run dev:pwa
npm run dev:desktop
```

Run each `dev` command in its own terminal.

```bash
npm run typecheck
npm run lint
npm test
cargo test
```

See [`plans/`](plans/README.md) for the roadmap and [`docs/adr/`](docs/adr/ADR-001-pwa-lan-security-profile.md) for the LAN security decision.

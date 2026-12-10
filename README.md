<a href="https://gianlucarea.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-light.svg">
    <img src="./assets/profile-dark.svg" alt="Gianluca Rea — Software Engineer. Backends. Systems. Developer tools." width="1200">
  </picture>
</a>

# Hi, I'm Gianluca 👋

I write Java/Spring Boot for a living and terminal tools in Go and Rust for fun. My curiosity started with a broken package on Ubuntu 12.04 and it has never recovered.

```text
$ help
help                list commands
whoami              the short version
projects            list projects
posts               list posts
now                 what I am up to
open <slug>         open a project or post

$ whoami
Gianluca. Software engineer in L'Aquila. Java and Spring Boot by day,
Go and Rust by night. Husband, dad, football, history.

$ projects
interpreter       — M68K Interpreter: 68000 emulator in the browser
parley            — git-friendly TUI HTTP client with TOML collections
tortuga           — terminal HTTP endpoint monitor, live TUI + alerts
weather-delay     — ML study on train delay prediction
autonomous-coworking, mop-nd   (uni projects, we don't talk about them)

$ now
updated December 2026
Building:  rebuilding my site as a terminal-flavoured corner of the internet,
           and keeping m68k-interpreter, Parley and Tortuga alive.
Learning:  about to start Designing Data-Intensive Applications.
Reading:   history, as always. More philosophy, properly this time.
Less of:   reaching for my phone.

$ foobar
foobar: command not found. Try `help`.
```

Want the real one? [Type these commands on gianlucarea.dev](https://gianlucarea.dev). Same commands, plus `theme`, `uses` and `guestbook`.

## What I build

**[Parley](https://github.com/gianlucarea/parley)** · Go · Bubble Tea
Terminal HTTP client where requests are TOML files. Diff your API calls in a PR like a normal person. `{{VAR}}` substitution, named environments, curl export. Postman without the 2 GB browser tab.

**[Tortuga](https://github.com/gianlucarea/tortuga)** · Rust · Tokio · ratatui
Endpoint monitor. One Tokio task per endpoint, so a slow service can't stall the others. Live dashboard, Telegram/Slack/Discord alerts, uptime persisted across restarts.
```bash
git clone https://github.com/gianlucarea/tortuga && cd tortuga
cargo build --release && ./target/release/tortuga
```

**[M68K Interpreter](https://github.com/gianlucarea/m68k-interpreter)** · TypeScript · React · [live demo](https://gianlucarea.dev/m68k-interpreter/)
Motorola 68000 emulator in the browser. Hand-written parser and CPU core, 50+ instructions, 300+ tests, and undo/redo through immutable state snapshots. Real silicon never had undo.
```asm
MOVEQ #40, D0
ADDQ.L #2, D0   ; D0 = ?
END
```

## Stack

`Go` `Rust` `TypeScript` `React` · `Java` `Spring Boot` `WebClient` · `Oracle` `PostgreSQL` `Redis` `RabbitMQ` · `Docker` `GitHub Actions` `Grafana`

## Find me

[gianlucarea.dev](https://gianlucarea.dev) · [Blog](https://gianlucarea.dev/posts) · [LinkedIn](https://www.linkedin.com/in/gianlucarea) · [Email](mailto:gianlucarea.work@gmail.com)

Open an issue on any of the repos above. PRs welcome, bad puns required.

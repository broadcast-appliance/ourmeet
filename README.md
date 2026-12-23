**English** · [Español](README.es.md)

<h1 align="center">OurMeet</h1>

<p align="center">
  <strong>One link, one room, and it is recorded.</strong><br>
  Meetings with some people at the table and others at home, where everyone sees the same thing.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

In a hybrid meeting, those at home usually see a distant table and hear half of it. OurMeet shows them who is
speaking, the document and the topic, and keeps the recording for whoever could not come.

## What you can do

- **Invite with a link.** People join from their browser with camera and microphone, with nothing to install. You
  let them in from the waiting room.
- **Keep to the topics.** The list is always in view, with the one you are discussing marked.
- **Show the document, the group or whoever is speaking.** You switch with one click.
- **Keep turns in order.** A speakers' list for when everyone wants to talk at once.
- **Keep the recording on your own computer.** And share the documents on a page when you finish.
- **Ask for what you need in plain words.** "Set up Monday's meeting with the pending topics", "What was left
  pending from last Monday?". The built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

## Start from a meeting, not from a blank screen

| Template | When to use it |
|---|---|
| **Small meeting** | Up to ten people |
| **Room and remote** | Some at the table, others at home |
| **Board** | Topics, documents and minutes |
| **Present to a client** | Your screen and your camera |

Your meetings appear on the start screen, ready to repeat. Five steps take you from the documents to the
recording: prepare, invite, test, meeting, finish.

Four themes change the whole look with one click: Coral, Forest, Plum and Night.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourmeet.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourmeet/BASE)"
make deps
make app VERSION_ARCHIVO=../ourmeet/version.json BUILD_DIR=build/ourmeet
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurMeet is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).

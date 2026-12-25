**English** · [Español](README.es.md)

<h1 align="center">OurMeet</h1>

<p align="center">
  <strong>One link to join, topics with their time, and the minutes written.</strong><br>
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
- **Finish on time.** Each topic has its minutes and who leads it. You see how much is left and what time it will
  really end.
- **Write down who does what.** Decisions, tasks with a name and a date, and what was left open. If who or when is
  missing, it is flagged. Anything marked “Only for us” stays off the page, the minutes and the picture.
- **Have the minutes written when you finish.** The full version for everyone and each person's own part. The next
  meeting starts with what is still pending.
- **Show the document, the group or whoever is speaking.** You switch with one click.
- **Use the Bosch microphones on the table.** If your room has them, opening one brings up the name and the camera of
  whoever is speaking, and you can always switch to manual. So far it is tested with simulated equipment.
- **Keep turns in order.** Raised hands appear in order, and anyone who cannot talk writes in the chat.
- **Keep the current topic in view.** The topic, until what time and what comes next, inside the picture, with the theme and
  text size you choose.
- **Cover what must not be seen.** Computer notifications or a column of prices, by dragging over the picture.
- **Add captions with one button.** What is said in the room appears as text for anyone who needs to read it.
- **Know before you start that all is ready.** Microphone, camera, link and room to record, with what to do if
  something is missing.
- **Keep the recording on your own computer.** People who joined with the link can see it is being recorded.
- **Give each meeting its own page.** Topics with their times, documents, decisions and everyone's tasks, only for
  people with the link. Whoever missed it catches up there.
- **Keep it off the internet.** Streaming is a separate step, chosen on purpose.
- **Ask for what you need in plain words.** "Set up Monday's meeting with the pending topics", "What was left
  pending from last Monday?". The built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a meeting, not from a blank screen

| Template | When to use it |
|---|---|
| **Small meeting** | Up to ten people |
| **Hybrid working meeting** | Some at the table, others at home |
| **Board meeting** | Topics, documents and minutes |
| **Client presentation** | Your screen and your camera |

Your meetings appear on the start screen, ready to repeat. Six steps take you from the topics to the
minutes: prepare, invite, test, show, meeting, finish.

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

**English** · [Español](README.es.md)

<h1 align="center">OurClass</h1>

<p align="center">
  <strong>Teach the students in the room and the ones at home, in the same class.</strong><br>
  Your camera, your slides and your students' questions in one window, made for teachers.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

Teaching a hybrid class usually means a video call, a slide viewer, a recorder and a chat, all open at once,
while thirty people wait for you. OurClass puts them together. Pick the kind of class, share a link, and teach.

## What you can do

- **Bring in students who are at home.** They open a link in their browser and join with camera and
  microphone. They install nothing, and you decide who comes in from the waiting room.
- **Switch what everyone sees with one click.** You, your PDF, the whole group, or the student who is
  asking. Each view is a thumbnail, so you know what you are about to show.
- **Take questions without losing the thread.** Students send them and vote for the ones they share. You
  put a question on screen or dismiss it.
- **Find out if they got it.** One button asks "Did you get it?" and every student answers on their phone,
  without giving a name. The question and the results also go on the projector.
- **Take attendance without calling names.** Paste the class list once. Students who join from home are marked
  by themselves; the ones in the room, with one tap. Then copy it for the school office.
- **Record the class for whoever missed it.** The recording is saved on your computer. You can also stream
  live to YouTube, with a link that does not show up in searches.
- **Send a single link.** The class has a page with a key: students join, answer, download the materials and see
  the homework there. Without the link, the page shows nothing.
- **Protect the children on camera.** If you stream, their faces go out covered. Mark once whoever must not be
  shown and, when they speak from home, only their voice goes out. It is not infallible and does not replace
  permission.
- **Cover the class instantly.** If something shows that should not, one button turns the stream and the
  recording black and silent.
- **Ask for what you need in plain words.** "Build a 40-minute class on the cell", "Prepare a review", "Show
  another example with a cake". The built-in assistant sets it up.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a class, not from a blank screen

| Template | When to use it |
|---|---|
| **Hybrid class** | Some students in the room, others at home |
| **Recorded class** | Just you and your slides, to share later |
| **Workshop** | Everyone sees each other and takes part |
| **Online class or talk** | With registration, questions and handouts |

Classes you save appear on the start screen, ready to open again. To get one ready, six steps take you from
the topics to the recording: prepare, materials, test, if you stream, attendance, finish.

Four themes change the whole look with one click: Playground, Chalkboard, Notebook and Night.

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
git clone https://github.com/broadcast-appliance/ourclass.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourclass/BASE)"
make deps
make app VERSION_ARCHIVO=../ourclass/version.json BUILD_DIR=build/ourclass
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

OurClass is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).

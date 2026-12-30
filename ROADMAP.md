# Roadmap

| Step | What | Status | Done when |
|---|---|---|---|
| 1 | Kindle: client, forwarder and KPM package | ✅ | Runs on a Kindle Oasis 3, firmware 5.18.2 |
| 2 | reMarkable 2: does the same approach work | ✅ | See below |
| 3 | reMarkable 2: files in this repo, under `remarkable/` | ⬜ | Installs and removes cleanly from this repo |
| 4 | reMarkable 2: a `netbird` package for [Vellum](https://github.com/vellum-dev/vellum), kept on a fork | ⬜ | Tested on the tablet: install, restart, sleep, removal |
| 5 | reMarkable 2: test on a phone hotspot | ⬜ | The library answers over mobile data |
| 6 | A name that covers both devices, or a second repo | ⬜ | Decided |

## What is known about the reMarkable 2

Tested on one tablet, OS 3.29.1.0, NetBird client 0.86.1, December 2026.

- There is no tunnel driver, and the kernel only loads modules signed by reMarkable. So it needs userspace mode and `nblink`, as the Kindle does.
- `nblink` from this repo works there. The client uses about 50 MB of memory, `nblink` about 2 MB.
- The link is back about 20 seconds after waking from sleep, and 27 to 41 seconds after Wi-Fi returns.
- With disk encryption on, nothing in `/home` can start before the password is entered. A systemd unit wanted by `home.mount` starts after that.
- One night asleep with NetBird on: the battery went from 88 to 86 percent in 7.5 hours.

## Open: the name

Proposed: keep one repo and rename it, for example to `netbird-notun`, with `kindle/` and `remarkable/` in it. Both devices use the same idea and the same `nblink`. GitHub redirects the old address, and the Kindle package keeps its name. Against it: Kindle owners find the project by its name, so "Kindle" has to stay in the description and topics.

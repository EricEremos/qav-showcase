<a href="assets/qav-film-20261203.mp4"><img src="assets/qav-hero-20261203.png" width="100%" alt="qav. Measure the line. Straighten what's yours. Beside the headline, Qav's menu bar panel reads Slow: the line from This Mac to the internet has a loop at the provider; latency 18 ms without a download, 240 ms during one; Fix now turns on Calls first."></a>

<p align="center"><b>A Mac menu bar app that reads your whole connection as one line,<br>fixes the parts this Mac can fix, and checks every fix on and off.</b></p>

<p align="center"><a href="assets/qav-film-20261203.mp4">▶ Watch the 21-second film</a> · <a href="assets/qav-film-20261203-9x16.mp4">Vertical cut</a> · <a href="assets/qav-poster-20261203.png">Poster</a> · <a href="#development-status">Development status</a></p>

<p align="center"><img src="assets/qav-teaser-20261203.gif" width="100%" alt="Six seconds of the film: Qav's own line, with a loop at the provider, unties and lights from end to end."></p>

## See where it bends

<img src="assets/qav-feature-1-20261203.png" width="100%" alt="See where it bends. Qav's living line with a loop between router and provider, above the five stations This Mac, Wi-Fi, Router, Provider, Internet.">

Qav reads the connection as one line, **this Mac → Wi-Fi → router → provider → VPN → the web**, and shows where it bends. The verdict is one word and a lamp: *Fine.* *Slow.* *Fixed.*

## Fix what's yours

<img src="assets/qav-feature-2-20261203.png" width="100%" alt="Fix what's yours. Qav's Fixes panel: Speed limit, keeps downloads just under the cap; Calls first, sends calls before downloads; DNS repair, finds addresses that don't answer; Pause AirDrop, stops Wi-Fi from jumping.">

| Fix | What it does | Its limit |
|---|---|---|
| **Speed limit** | Holds this Mac's traffic just under the plan's cap, so the queue stays short and on this Mac. | Only this Mac's traffic; it can't go above the cap. |
| **Calls first** | Keeps the queue short and gives calls and video a small lane of their own. | A short queue plus a lane, not per-connection fair queueing. |
| **DNS repair** | Sends only the names your network misroutes to another resolver. | Everything else is untouched. |
| **Pause AirDrop** | Pauses the radio that makes Wi-Fi hop channels. | AirDrop, Sidecar and Universal Control pause too. |
| **Use iPhone data** | Sends this Mac's traffic over a USB iPhone, up to a daily limit. | Uses the iPhone plan's data. |

Each fix can be undone in one click.

## Keep only what helps

<img src="assets/qav-feature-3-20261203.png" width="100%" alt="Keep only what helps. Qav's results report: lag under load over 24 hours drops when the fixes turn on at 14:05. In the Fixes table, Speed limit and Calls first are Kept, DNS repair made no difference and is Turned off, Pause AirDrop is still Checking.">

**Proof** pauses each fix for a moment, measures both ways on your Mac, and turns off a fix that makes no difference on your line.

## Be honest about the rest

What Qav measures but cannot fix, such as a plan's cap or loss inside the provider's network, is listed plainly as *beyond reach*. Qav doesn't make a plan faster than it is; it removes what wastes the speed you already have.

## Development status

Qav is in development. There is no public download here, and its source and local connection records stay private.

<details>
<summary>About the film and the pictures</summary>

Every product picture on this page was drawn by Qav itself from its newest code (commit of 28 November 2026): its snapshot mode for the panels and windows, and its own Metal line renderer stepped at 30 frames a second for the film. They use the sample data the app ships for design checks, so the figures are sample readings, not a measurement of a real line. The film adds the dark ground, the type, a cursor, amber rings and camera moves; its sound is synthesized for this film. Rendered 3 December 2026.

</details>

---

[More projects by Hyunjun (Eric) Kim](https://github.com/EricEremos) · [Portfolio](https://eric-kim.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/ericmos/)

# Head tracking: the missing input for video games

**Look around with your head. Aim with your mouse or controller. All you need is a webcam.**

In most games, where you look is where you aim. Head tracking breaks that link: your head moves the view while your mouse or controller keeps aiming, so you can glance at a mirror or lean around a corner without your crosshair following.

Sim racers and flight simmers have played this way for decades, but it has stayed stuck in that niche.

**I think it deserves to be in every game.**

<p align="center"><img src="assets/readme-clip.gif" width="600" alt="Head tracking in Portal 2: the view turns with the player's head, shown in a face camera at the bottom of the frame."></p>

Hey, I'm Loop, and I'm trying to make head tracking finally happen, for everybody.

---

## For players: [HeadStart](https://github.com/itsloopyo/headstart)

HeadStart adds head tracking to **138 PC games**. 72 of them also support stereoscopic 3D and VR. It's free on Windows and Linux, with no ads or telemetry. On Linux, use Proton for Windows games.

- **On a monitor**, select **Webcam** on the **Tracker** page, press **Start**, then launch a game from **Games**.
- **In [stereoscopic 3D](https://github.com/itsloopyo/headstart/blob/main/docs/3d.md)**, use a 3D display or red and cyan glasses on a regular screen. Head tracking is optional.
- **In [VR](https://github.com/itsloopyo/headstart/blob/main/docs/vr.md)**, your OpenXR headset tracks your head. You still move and aim with the game's usual controls. HeadStart doesn't support VR motion controls.

Turn on **3D display** or **VR headset** in HeadStart to see which games support that mode.

<p align="center">
  <a href="https://github.com/itsloopyo/headstart/releases/latest"><b>Download HeadStart</b></a><br>
  <a href="https://github.com/itsloopyo/headstart#supported-games">Supported games</a> ·
  <a href="https://headstart.decoupled.cam/">Website</a> ·
  <a href="https://headstart.decoupled.cam/announcement/#an-agentic-year-in-review---scope-creep-the-musical">The story behind it</a>
</p>

<p align="center"><a href="https://github.com/itsloopyo/headstart"><img src="https://raw.githubusercontent.com/itsloopyo/headstart/main/assets/games-page.jpg" width="720" alt="HeadStart's Games page"></a></p>

No webcam? **[Headcam](https://headcam.app)** is my free app that turns your iPhone or Android phone into a head tracker. HeadStart also works with any [OpenTrack](https://github.com/opentrack/opentrack) compatible tracker.

HeadStart injects code into running games, which can trip anti-cheat. Please read the [anti-cheat and multiplayer guide](https://github.com/itsloopyo/headstart#anti-cheat-and-multiplayer) before you play online.

---

## For developers

- **[headshot-runtime](https://github.com/itsloopyo/headshot-runtime)** adds webcam head tracking to your own game or app, with nothing extra for your players to install. It covers Godot, Unity, Unreal, the web, iOS, Android, and anything that can call C. It's what does the webcam tracking in HeadStart, and it's free to use in games, commercial ones included, with only a credit.
- **[cameraunlock-core](https://github.com/itsloopyo/cameraunlock-core)** is the shared library HeadStart is built on. It takes head pose from an OpenTrack compatible tracker, turns it into camera movement, and keeps aim separate from the view. It's MIT licensed, in C# and C++.

---

## Support

HeadStart is free, and always will be.

If you'd like to support the work, [Patreon](https://www.patreon.com/itsloopyo) backers help fund new games, fixes and whatever I build next. Backers also get access to [Lab](https://lab.decoupled.cam), [Hivemind](https://www.patreon.com/itsloopyo/posts/hivemind-177544573) and any other tooling I build.

You can also support me on [Ko-fi](https://ko-fi.com/itsloopyo) or [GitHub Sponsors](https://github.com/sponsors/itsloopyo).

Want to suggest a game, report a bug, or just hang out? Join the [Discord](https://discord.gg/8H97rteh3b).

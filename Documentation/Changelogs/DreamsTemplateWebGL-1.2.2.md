### Bugfixes

1. YouTube Playables: a pause stops games with `Run In Background` completely. Before, Unity still ran and drew one frame per second in such a game during a pause, from an interval timer of its own that goes past the main loop, although YouTube wants no game loop and no rendering until the resume. MirraGamesRouter switches `Run In Background` on in every web game, whatever the Player Settings say.
2. `setInterval` timers that call a function and are set after the template's YouTube script skip the ticks of a pause and go on after the resume. They do not make up for skipped ticks. The timers that the YouTube SDK sets while it loads are not affected, and pages without YouTube mode are unchanged.
3. The `youtube` check watches 3.5 seconds of a pause instead of half a second, and the YouTube test builds have `Run In Background` on, so it notices frames that come from a timer.

### Known issues

1. A video of a Unity `VideoPlayer` plays on during a YouTube pause, as before. When a looping video reaches its end in a pause, Unity may not raise `loopPointReached` for that loop; the next loops raise it again.
2. This release was checked in Chrome with Unity 2022.3.62f3, 6000.3.31f1 and 6000.7.1f1, for the last two only in YouTube mode. Firefox and WebKit were not run.
3. The known issues of 1.2.1 still apply.

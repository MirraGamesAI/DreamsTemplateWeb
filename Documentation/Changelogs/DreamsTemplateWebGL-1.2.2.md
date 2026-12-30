### Bugfixes

1. YouTube Playables: a pause stops games with `Run In Background` completely. Before, Unity still ran and drew one frame per second in such a game during a pause, from an interval timer of its own that goes past the main loop, although YouTube wants no game loop and no rendering until the resume. MirraGamesRouter switches `Run In Background` on in every web game, whatever the Player Settings say.
2. All `setInterval` timers that are set after the template's YouTube script skip the ticks of a pause and go on after the resume. They do not make up for skipped ticks. The timers that the YouTube SDK sets while it loads are not affected, and pages without YouTube mode are unchanged.
3. The `youtube` check watches 3.5 seconds of a pause instead of half a second, and the YouTube test builds have `Run In Background` on, so it notices frames that come from a timer.

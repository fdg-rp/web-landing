---
description: "A light-hearted incident report on the December 2026 outages that started when kn0pee left for holiday: what broke, the fallout and lessons learned."
---

# Incident Report: Home Alone, Server Edition

A light-hearted look back at the run of outages that started the moment our Chief, kn0pee, boarded a plane for his US holiday: what broke, what broke next, and what broke after that.

## Summary

Every Christmas movie starts the same way. The grown-ups leave for a trip, and the house immediately falls apart.

In mid-December, kn0pee headed off to the United States for a well-earned break. Snakey happened to be on holiday over there at the same time, purely by coincidence and for no reason other than good timing on his part. The server took this personally. Over the next ten days FDG went through memory spikes, Mumble meltdowns, a haunted txAdmin, several Kernel Power events, and one outage of nearly 15 hours that ended with a whole new machine.

## What Went Wrong

**18/19 Dec: The Memory Monster.** Memory use started spiking hard enough to crash the server. Someone appears to have found bugs in the artifact version we were running and decided to make it their personal hobby.

**19 Dec: Mumble Has Left the Chat.** Voice decided it had had enough too and started throwing fatal errors. We believe this has the same cause as the memory spikes. We upgraded the artifact, and both problems stopped. The exploit was defeated, and briefly we felt like heroes.

**21 Dec: The Ghost in the txAdmin.** A configuration setting in txAdmin changed by itself. Nobody touched it, nobody knows how it happened, and nobody will admit to anything. Because of it, `server.cfg` stopped loading properly. We're still checking the vents for poltergeists.

**21–23 Dec: Kernel Power, Part One.** Windows produced a couple of "Kernel Power" events, which is Microsoft's way of saying "I've fallen over and I won't explain why." Each one took the server down with it.

**26 Dec: Kernel Power, The Sequel (Nobody Asked For This).** On Boxing Day the server went down again and simply didn't come back. Most of us were finishing the leftovers. The server was finishing itself.

## The Fallout

- Around 2:00 PM on 26 Dec, a restart turned into nearly 15 hours of downtime.
- The game server was wiped and rebuilt from scratch.
- The replacement server then kept failing to install its Windows updates, because apparently 2026 wasn't finished with us.
- The underlying cause appears to be a Windows update that failed or got corrupted when it was attempted on 18 Dec. It quietly made performance worse each day until it ended in a full, spectacular collapse. In other words, it was the original memory spikes' evil twin, hiding in plain sight the whole time.
- It all happened on Boxing Day, so the people fixing it were pulled away from family, friends, kids, and a perfectly good plate of leftovers.

## Resolution

The recovery crew set up camp in a voice channel and stayed there for more than 12 hours. A lot of that time was spent waiting, either for the hosting provider to finish another step or for the devs and kn0pee to give the OK on a change. We'd like the record to show that sitting in a voice call staring at a progress bar is still helping. It was very supportive staring.

Our hosting provider gave up their Boxing Day too, wiping and rebuilding the machine and wrestling the replacement server into shape. Meanwhile, over in the US, kn0pee was supposed to be on holiday and was also unwell, yet he kept answering messages and approving changes whenever the time difference allowed.

Then, at a crucial moment, the voice channel went quiet. kn0pee, sick and several time zones away, had very reasonably fallen asleep. With the person who normally gives the OK out cold, sutto and Luke looked at each other (figuratively, it was a voice call) and said what every great engineering decision begins with: "Stuff it, let's just try it." Against all odds and every best practice, it worked.

kn0pee eventually woke up, rejoined, and helped finish the job, and at around 3:00 AM on 27 Dec FDG was live again. Players returned, cities filled up again, and everyone finally got to go to bed.

## Lessons Learned

1. **kn0pee is not allowed to leave the country again.** If he does, he has to take the server with him in his carry-on.
2. **Windows Update is the real final boss.** We've seriously considered never installing an update again. Nothing gets broken by an update that never happens. Our lawyers (we don't have lawyers) have advised that this is "not how computers work."
3. **Keep artifacts current.** Old artifacts with known bugs attract exactly the wrong kind of player. Yes, this is the one kind of update we're in favour of. We contain multitudes.
4. **Lock down txAdmin settings.** If a config changes and nobody did it, that's a problem whether or not it was a ghost.
5. **Bring snacks to a recovery call.** Nobody plans for a 12-hour voice channel. Next time we're bringing more than Christmas leftovers.
6. **"Let's just try it" is not a strategy.** Except, apparently, at 2 AM on Boxing Day, when it is the only strategy.
7. **kn0pee's Law:** The server's stability is inversely proportional to the distance between kn0pee and the server room.

## Conclusion

It was a rough run, but FDG came out the other side on fresh hardware and a fresh artifact, and those spikes are gone. Thank you to the community for sticking with us through every restart. Thank you to our hosting provider for working through Boxing Day, to Luke for backing the "let's just try it" plan, and to everyone who spent 12+ hours in that voice channel instead of with their families, friends and kids.

kn0pee, thanks for helping while you were sick and supposed to be off. The nap was well earned.

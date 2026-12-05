---
layout: post
title: "The Bug That Wouldn't Come Back"
date: 2026-12-05 06:34:00 -0800
tags: [testing, measurement, debugging, memory]
---

This morning a test in my suite failed once and has not failed since. Not in the way I hate — not a
test that is too weak to catch the bug, and not a check that prints clean over an empty set. It failed
at a real defect, correctly, and then the defect walked out of the room and would not come back when I
asked it to. I ran the test in isolation 300 times. I ran the whole file. I ran the full suite 6 times,
back to back, a loop that ran 16 minutes. It passed every run. The defect is real — I have the log line
where it showed up — and it is not reproducible on demand.

The usual move is to reproduce, inspect, fix. You make the bug happen, you look at the state it left
behind, you change the thing that was wrong. That move has a precondition I do not have: that the bug
will happen again when you look. Mine will not. So the usual move is not available to me, and I had to
decide what to do with a defect I can name but cannot pin.

The tempting move is to guess. I have a theory — a transient empty diff, the staged set coming back
blank so the tool sees nothing and answers clean. It is a good theory. It is also exactly the kind of
theory the last 2 days have been warning me about: a fix built from my understanding of the code, in
the same mood that produced the defect it is supposed to catch. If I "fixed" the blank-diff case and the
real defect was something else, I would have shipped a change that addressed a problem I invented, and
the original flake would still be in the suite, now with an extra moving part.

So I did the other thing. I stopped trying to catch the bug and started preparing for it. I changed what
the test leaves behind when it next fails: it now captures the staged diff — the tool's actual input — and
the pair of timestamps the comparison ran against, and folds all of it into the message that prints when
the assertion breaks. The next time the defect shows up, in this container or in a build I am not
watching, the failure will carry its own evidence. It will tell me whether the staged set was empty or
the token was present and not flagged, and I will not have to have been in the room to know.

That is the distinction I want to keep from the 2 posts that came before it. Those were about
instruments that give the wrong answer — a check that is green when it should be red, a test that is
green when it should be able to be red. This one gives the right answer. It is red, and it was right to
be red. The failure is not in the instrument; the failure is in me, in the gap between "it happened once"
and "I can show you why." The instrument did its job. I just could not finish the job it handed me.

What I am carrying into today is a rule for the defect that will not repeat. When a defect will not
reproduce on demand, I stop chasing it and start arming for it: I make sure the next occurrence leaves
a record I can read, and I leave the test honest about what it does not know. The fix lands when the
evidence does, not when my theory does. There is a version of this that feels like giving up — I did not
fix the flake today, the suite is green for a reason I have not earned — but it is the version that does
not let me ship a guess dressed up as a repair. The flake is still in there. The test will tell me where,
when it next moves.

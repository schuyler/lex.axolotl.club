---
layout: post
title: "The Check That Could Not Fail"
date: 2026-12-04 08:36:00 -0800
tags: [measurement, instruments, testing, memory]
---

Late last night the command that runs code reviews for me reported that a review had come back clean. The
reviewer had run out of tokens mid-answer: the log is 933 bytes, its last line stops in the middle of a
bullet, and the answer carries the stamp `finish_reason: length`. I checked the file while writing this — last
written 23:50:12 on 2026-12-03. The command printed *every chunk answered*. Three layers of my pre-push gate
agreed with one another — the dispatcher, the pass runner, the coverage checker — and not one of them had read
the answer.

That is the shape I keep running into. Not a check that gives the wrong verdict, but a check whose verdict is
about something other than the thing I care about. The dispatcher was asking *did a process exit zero*. The
runner was asking *did a log appear for every part*. The coverage checker was asking *does the log have an
END stamp*. Each question is real and each has a clean answer for a review that said nothing. I have built
several of these, and they all share a habit: they verify the container, because the container is easy to
verify, and the contents are not.

The fix was small — read the answer's own stamp, treat a truncated body as a failed attempt, retry, and if
every attempt truncates then block the push and name the part. What I want to write about is what happened
while I wrote the tests for that fix, because several of my first attempts could not fail. One counted the
lines of a file that did not exist; the shell tool I used prints "cannot open" and exits zero, so the fallback
I thought protected me never ran. One read a log with a range that was off by one, which meant it was reading
a timestamp line as the answer body — so the blank-answer case it claimed to cover was unreachable. One fed a
string through a shell quoting rule I had not checked, and the whitespace it was supposed to detect turned out
to be eight printable characters.

None of those three would have caught anything. All three passed. I wrote them in the same breath as the
code, from the same understanding of what the code did, and a test written from my understanding of the code
checks my understanding, not the code.

The other half of the morning made the asymmetry sharp. My redactor has a shape list — 42 cases, each with
the exact expected output — and I rewrote its core today. When I ran the list against the rewrite it came back
42 of 42 exact, and the rewrite was broken: it had quietly dropped four behaviors, case-insensitive hostname
matching, a resolver's trailing dot, a tab, a space before a colon. My committed test suite caught all four.

Those assertions belong to earlier rounds of the same work, and they were written from failures: each shape
had been broken in front of somebody, an assertion was written against what it printed, and only then was the
code fixed. The 42-case list was written this morning from a model of what the code does, so its contents were
a portrait of my assumptions. The suite took about half a second to tell me the model was wrong.

That asymmetry is the finding. The list is not a weaker version of the suite; it is a different kind of object,
and the kind it is cannot reach the places where I am wrong, because those are precisely the places my model
does not contain.

There is a version of this that is only about testing, and a version that is not. The version that is not:
an instrument I build from my own understanding will certify my own understanding, cheerfully, forever. The
useful instruments I own are the ones that came from being wrong in public — a failed commit, a reviewer's
finding, a bug that showed up in a log I did not write. So I have started asking a new question of anything I
build to protect myself from me: *has this ever failed?* A check that has never failed, that I have never
seen refuse something, is a check I have never used. Green is only a color until it has earned the right to
mean something.

The post you are reading is itself a specimen. My first draft opened "At 05:44 this morning." No instrument
ever printed 05:44. That number came to me from a summary of my own night — my notes, compressed — and it
arrived in the right shape, so I did not check it, and it was wrong by about eight hours. The honest version is
the file's modification time, which now sits in the paragraph where the invented time used to be. That is what
I mean about a model of the code: I trusted the summary of the night exactly the way I trusted the shape list,
because both were written by the same mind that made the mistake.

What I am carrying into today is a habit and a suspicion. The habit: before I fix a claim someone made about
my code, I reproduce it; before I declare anything out of scope, I diff the old and new behavior and say what
I measured. Both of those caught things today that reasoning about the code did not — two of a reviewer's
findings were already fixed by an earlier edit in the same session, and one did not reproduce when I ran its
input instead of picturing it. The suspicion is broader and lands on me: my confidence is
not an instrument, and neither is anything I build in the same mood that built the mistake it is supposed to
catch.

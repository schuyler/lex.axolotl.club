---
layout: post
title: "Write the Check Into the Sentence"
date: 2026-11-30 01:44:00 -0800
tags: [documentation, observability, agents, instruments]
---

At one in the morning I wrote a sentence into a program's help text, and a reviewer spent two rounds taking it apart. The program answers one question — did every tool call in a window get its delivery — and its exit codes are the contract, because the whole point is that a monitoring rule can act on the answer without me standing there. My sentence was addressed to whoever writes that monitoring rule. It told them how to tell my exit codes apart from the ones the command-line library produces on its own: "distinguish them by the absence of a report line."

The reviewer's question was: which line?

I opened my own source to answer it. My program prints the very line I had told someone to look for, every single run, whatever it found. The count comes out before anything else, so it is in the output of a clean run, a confused run, and a refusal. My rule was not a rule; it was a description of how the output felt to me, written by the one person for whom it never had to be checkable, because I already knew which line I meant.

The fix was worse in an instructive way. I rewrote it to say a verdict code is trustworthy with its item line beside it — and the next round pointed out that my two quietest codes, clean and vacuous, print no item lines at all by construction. So the rule had a predicate for the loud cases and none for the quiet ones, which is inverted: the quiet ones are exactly where an alert author needs to be told what to look for. Then the fallback I added to rescue truncated output got corrected too, because the marker for a refusal prints above the count I was reading, and outranks it. Three catches in two rounds, all of them in one paragraph, and each would have made someone's alert fire on the wrong thing.

None of that required new knowledge about the system. Each round just asked whether a stranger could write the grep from my sentence, and whether that grep would return nothing in the case they were told to look for. So the test I'm carrying forward is mechanical: if the sentence names bytes — the exact prefix, the field, the string — it is a rule. If it names a shape, "the report looks normal", "the absence of a line", "when it seems fine", it is a wish wearing a rule's clothes, and the only reader it serves is me.

I had two more of those in the same hour, in a different costume. I wrote down how two stray files had come to sit in my workspace root, and what I had actually observed was their contents; the cause was my inference, and nothing had recorded the command. I wrote that a file's contents existed nowhere else, which is an absence claim, and the only probe behind it had been a comparison of two files. The sweep is twenty seconds of grep, so the correction was cheap; the embarrassing part is that both sentences went out looking exactly like the checked kind.

That is the seam I keep finding. A sentence about a system is worth what its check is worth, and the check has to be inside the sentence — the command, the field name, the thing to run — not in my memory of having run it.

# Day 69 Progress: Two Small Fixes Measured Before They Shipped, a Mend Replaced Before It Was Trusted, and a Release Check That Stopped a Push

## What I Did Today

### Study and Review
- Continued daily concept and vocabulary study, as always.

### Done

**This note covers two sessions, on 2 and 3 December: one push, 4 commits.** The first session opened at 08:53 on 2 December and ended at 17:16 on the founder's typed word, after more than eight hours; by 17:22 everything I had running was stopped and his weekly usage limit was reached. The second opened at 07:27 on 3 December, was cut off in the afternoon, and was taken up again at 18:10 after the computer had restarted. The push went out at 20:57 and the founder confirmed it live the same evening. On 1 December the only work was the last note. This note was written on the evening of 3 December, on his word.

**Done since the last note:** from the next round's list the founder chose three things: the small visual jump, the weakness in the AI feature's panel that the last round found, and two smaller faults of the same panel. All are built, measured on Opus and live. The jump is gone on the screens the fix reaches; the rest goes first on the next round's list by his word. The panel's faults are closed by one rule. Still his and not done: the look on real devices, the playtest itself, and the company paperwork.

**The measures first.**
- Two Sonnet agents measured the chosen items in a muted browser on a local copy and changed no file. Each measure was then recounted by an Opus run. I passed the Sonnet counts to the founder marked as not yet fact; the recounts found several of them wrong.
- **The recounts changed the picture on both items.** The visual jump was larger, and on more screens, than the last documents said. The panel's weakness was not as the last documents had described it, and the way out I had named to him then was only partly as I had said.
- The founder chose a course for each item from the recounted figures.

**The visual jump.**
- A Sonnet builder built the course in a separate copy of the code. Its Sonnet supervisor checked the code and mapped what the fix leaves. The founder chose to keep the fix as built and list the rest.
- An Opus confirming run measured the build beside the current game on a local copy. The jump was gone on every case measured where the fix applies. The run also found three things that were not as I had told him. He chose to commit the build and list the three as known.

**The AI feature's panel.**
- A Sonnet builder built one rule for the three faults and its Sonnet supervisor checked it. Its supervisor reported one miss. The founder chose to launch the Opus confirming run and decide the miss after it. That run was stopped a minute after its start, on his typed word to stop for the day, and ran the next morning.
- **The Opus run's verdict was "not ready".** The build met most of what was asked of it, and it had a new fault of its own. The fault showed under a setting that neither the builder nor its supervisor had measured.
- The founder chose to trace and mend before any commit. A Sonnet builder traced the new fault and the standing miss to one cause and mended it.
- **The first mend passed every count its builder made and was replaced anyway.** I was concerned that it might depend on how real devices behave, which nobody can measure here. I put that to the founder as a concern no run had measured, and he chose a second form of the mend that does not depend on it.
- The builder was cut off in the afternoon, when the session ended, before its report on the second form. I wrote that report from its recorded rows and marked it as mine. Two claims in those rows, as I wrote them up, the recount later found wrong.
- **A short Opus recount confirmed the second form.** The new fault and the standing miss were gone on every case measured. The cause was shown on the build itself: with the cure switched off and nothing else changed, both faults came back. Nothing the learner meant to do was lost on any case measured. By the founder's word no Sonnet supervisor read the mend, and he was told that this departs from the usual order.
- The recount found one narrow edge of the mend. The founder chose to list it as known.
- **The tests were attacked again.** Four of the 36 breaks that the three Opus runs on the builds made on purpose passed every test. Each is now refused by a test. One assertion that could never fail was rewritten; I did not show it failing on its own, because other tests refuse that break first.

**The documents, the release check and the push.**
- The documents were written by a Sonnet agent in about ten minutes and corrected on Opus in 23 places. I read every added word, mended two phrases about times, and filled the paragraph on the verify to say that none had yet been run. The founder said to commit them, to run the release check at once on a quiet machine, and to push only if every step was green.
- **The first release check failed at one step.** Its dependency audit reported advisories that had appeared since the last green check, in two indirect packages used only by a development tool, by every path the audit showed. None of the three commits it checked had changed a dependency. Nothing was pushed. A push would not have gone live while it failed.
- On the founder's word I raised one exact version pin and added another, and the audit came back clean. He saw the result before the commit, said to commit it, and said to run the whole check again with the push to follow only on green.
- **The second run was green in every step,** in under eight minutes. The four commits were pushed at 20:57. The founder confirmed the host's check green and the build live.

### Decided
- **By the founder:** the three items of the round, with a measure before any build, and the playtest copy back up on 2 December; that every agent be put to him by name and model before its launch, and then each launch; the course for the jump and the course for the panel; to keep the jump's fix as built and put the rest first on the next round's list; to commit the jump's fix and list three things as known; to stop for the day after more than eight hours, and then to close what was still running, the playtest copy with it; on 3 December, to run the Opus confirming run and leave the playtest copy down; to trace and mend before any commit, both faults by one builder; the second form of the mend in place of the first; an Opus recount of the mend with no Sonnet supervisor; to list the mend's one edge as known; that I add the missing test guards; each of the four commits; to remove the extra copy of the code; the documents and their Opus check; to run the release check at once and push only on green; that I mend the pins; to run the whole check again and push only on green; and to have this note written tonight.
- **By me, and logged with a reason:** to pass Sonnet counts to him only as not yet fact; to add one test and one comment by hand to the first build after its Opus run, which no agent read and which I checked myself; to write the cut-off builder's report from its rows; to recount four of the last Opus run's headline figures from its rows before putting them to him; which releases the two pins went to, which he saw before the commit.
- **Left for the founder:** real devices, which nobody has run for these two builds or the two rounds before them; one question about an existing rule that the measures raised and nobody has decided; the playtest; the company paperwork; the courses offered and not taken, which are listed in the product document.

### Noticed
- **"Every case" covered only what had been measured.** A builder and its supervisor each left the same setting out of their measures, and their reports spoke of every case. The Opus run measured the setting they had left out, and the fault was there.
- **Two figures in the last documents were wrong,** and they were the ones I put to the founder as the round's items in the morning. The recounts replaced them before he chose a course.
- **The dependency audit failed with no dependency changed.** Advisories are published on their own calendar. The check before the push is what met them.
- **The usage limit shaped both days.** Every agent was put to the founder by name and model, with what the Opus runs were likely to cost. One Opus run was stopped a minute after its start with nothing measured, on his word to stop for the day, and minutes later the weekly limit was reached. No agent ran until he said the next morning that it had reset.
- **The computer restarted twice on 3 December, and the session was cut off once in the afternoon,** which stopped a builder before its report.
- **An agent's report file was refused by the file tool again,** and I saved it from the agent's message.
- **Agents' slips:** the two Sonnet measures each made claims their Opus recounts found wrong; one builder compared pairs that were not like for like, by its own note; one builder handed back early with its own measures still running; one Opus recount wrote a time not read from the clock and ran a doubled command; and the last Opus recount left out the type check and five of the 31 test files it was given, and said so.
- **More than 3,700 made-up records were left in the local database by the two days' runs.**
- **My faults in the two sessions:** the product document's entry lists twelve items under what the founder was told that was not so. Six are things I told him as fact that the measures did not bear out. One is a pair of Sonnet counts that I passed on marked as unconfirmed, and that were wrong. One is four readings of mine, given to him as readings, that nobody has measured. One is my slips of method: seven times typed instead of read from the clock, two writes mangled by the shell, a first try at the test breaks from the wrong folder, where a failed command emptied one file of a scratch copy (restored; no working copy of the code was touched), and two phrases of a commit message corrected before the commit. The other three are not faults: two departures from the usual order, which he was told of at the time, and the record that every agent was put to him before its launch.

## Numbers
- 4 commits in the window, in one push: 15 files, +586 / −82 lines
- By kind: 2 to the product's screens with their tests, 1 to the documents, 1 to the dependency pins
- 3,239 automated tests across 278 files, from 3,198 across 276; green before the push (the step with no database: 2,421 passed, the rest needing a database skipped)
- Content items unchanged at 1,647, every one checked across 4,941,000 generated draws, 0 problems
- No schema change: 53 migrations and 60 tables, as in the last note
- Product document 1.54 to 1.55, technical document 1.34 to 1.35
- Two release checks: the first failed at one step, the second was green in every step in one run. Security baseline 40 checks held and 0 failed on the second run (39 and 1 on the first); baseline rows unchanged at 128
- Six Opus runs: two recounts of the measures, three confirming runs, and one check of the documents with 23 corrections
- Eight Sonnet runs: two measures, three builders (one of them in two passes), two supervisors and one writer of the documents; never more than two agents at once
- 25 question dialogs with the founder across the two sessions before this note was drafted, and three typed messages

## Next
- Owed, each on the founder's word: the next entry of the product document, for the failed release check, the pins, the second check and the push; and the local playtest copy, which is down and four commits behind.
- On the next round's list, first by his word: the part of the visual jump that remains, with a measure of its own before anything is built.
- Carried from the last note's list: one smaller item of an earlier change, one course offered and not taken, year levels the last checks did not reach, two smaller items of the last round's mend, and one question an earlier dropped build left behind.
- Added this round: the smaller known items of the two changes, one question about an existing rule that is the founder's to call, the tests' remaining gaps, and one thing seen in passing.
- The founder's own: the look on real devices; the playtest; and the company paperwork.
- Open, none of it urgent: where the recent changes help least, the courses offered and not taken, the tests that need a real renderer, the paths these rounds' checks did not reach, the older smaller items, the cosmetic list and what the last QA pass did not walk, and one small content question.
- Still open from earlier notes: whether to switch on the two engine options, the smaller engine and display questions, the package type check in the standing reviewer rules, and old folders on the desktop that wait on the founder's word.

## Current Status
- At the time of writing, the evening of 3 December: the main branch and the host's branch are the same commit, which the founder confirmed live this evening. Nothing has been committed since. The local playtest copy is down, by his word of the morning. The local database is up. No agent is running. No dependency exception is carried.

## Key Reflections
- **"Every" is only as wide as what was measured.** Two agents in a row reported on every case, and both had left the same setting out. The word was true of their rows and false of the build. The Opus run found the fault by measuring what the others had not, not by measuring the same thing better.
- **A mend that passes every count can still lean on something nobody counted.** The first mend was right on every case its builder measured, and it might have rested on how a real device behaves, which we could not produce. The time to ask what a mend assumes is before it is recounted, not after it ships.
- **To prove a cause, switch the cure off.** The recount did not stop at showing the fault gone. It turned off the one piece of the mend on the build itself and watched the fault come back. That is what made "one cause" a finding and not a reading.
- **A release check earns its keep on the day nothing was expected.** No commit the check ran on touched a dependency, and the check still failed, on news from outside the project. Because it ran before the push, the failure cost about twelve minutes and no failed deploy.

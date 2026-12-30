# 53ON Harness with Qwen4 Max on WebVoyager: conditions and changes

Published before the first task. It replaces our earlier result ([steel-dev/leaderboard#87](https://github.com/steel-dev/leaderboard/pull/87)), whose tasks were not published first.

## Results (29 December 2026)

| | Passed | |
|---|---|---|
| **First verdict of the judge** | **590 of 615** | **95.93 %** |
| **After running the failed ones again, once each** | **604 of 615** | **98.21 %** |

Both numbers go together, always. The judge failed 25 tasks; 24 of them got a second verdict and 14 passed. The other one, Google Flights--26, met a human check and stays failed. Every verdict, first and second: [`verdicts.json`](verdicts.json).

**The evidence, task by task:** the answer, the verdict and the judge's reason in [`evidence/first.jsonl`](evidence/first.jsonl) and, for the ones run again, [`evidence/second.jsonl`](evidence/second.jsonl); the last five screenshots, the ones the judge saw, in [`evidence/screenshots/`](evidence/screenshots). The owner's name, address, account and mail are covered in these copies, after the judging; Amazon's top bar is covered whole.

| Site | Tasks | First verdict | After running the failed ones again |
|---|---|---|---|
| Allrecipes | 40 | 40 | 40 |
| Amazon | 40 | 39 | 39 |
| Apple | 40 | 37 | 38 |
| ArXiv | 43 | 41 | 42 |
| BBC News | 39 | 37 | 38 |
| Booking | 40 | 39 | 39 |
| Cambridge Dictionary | 41 | 40 | 40 |
| Coursera | 40 | 40 | 40 |
| ESPN | 44 | 41 | 43 |
| GitHub | 41 | 40 | 41 |
| Google Flights | 40 | 33 | 38 |
| Google Map | 40 | 38 | 39 |
| Google Search | 42 | 42 | 42 |
| Huggingface | 39 | 38 | 39 |
| Wolfram Alpha | 46 | 45 | 46 |
| **All** | **615** | **590** | **604** |

Also to say:

- **One repeated pass is unusual.** In the second run of Google Flights--24 the agent opened Chrome's own settings and switched JavaScript for google.com while it fought the site's error. Without it, the second number is 603.
- **The dates of three flights** moved to January (below). No. 4 and 5 failed first with the old dates and passed with the new ones.
- **The own check was softer than the judge.** It had approved 14 of the first 15 repeated tasks; the judge passed 7 of them.
- **A blind review.** Another session graded 40 tasks before it saw any verdict, and agreed with the judge on 39. It is the same model as the judge.
- **Starts over, for faults of ours:** all 40 Apple tasks, and the ten Hugging Face tasks already done, began again after the browser tool gave blank or missing screenshots.

## Conditions, as they were published before each part

1. **Tasks.** The same 615 tasks as #87, in [`tasks/`](tasks) with their SHA-256. Four of them (Booking--0, 2, 4 and 8) asked for days of December 2026 that have passed: they now ask for the same days of 2027 ([`moved_dates.json`](tasks/moved_dates.json)). The other 50 Booking and Google Flights tasks that say 2027 where the source list says 2026 are as they were in #87. All 615 count.
2. **Agent.** Three agents with Qwen4 Max (Alibaba API) in the 53ON Harness. They use only their own browser: no shell, files or other AIs. The harness memory is on, as it comes installed; it starts new, with nothing about these tasks, and the chat is cleared between tasks. The three share the owner's normal browser profile, with the owner's own sign-ins (such as Google), as in #87.
3. **Actions.** No working cap. Only a safety stop: 400 actions or six hours in one task, which counts as running out of time.
4. **Second look.** When an agent finishes a task, it gets the same message every time ([`review.txt`](review.txt)): check your answer against the request, and go back if something is missing. It never sees a grade or an expected answer.
5. **Laps.** A task runs again only if the agent itself says FAILED, gives no answer or runs out of time: three laps at most. Never because of a grade.
6. **Human checks.** The agent does not touch them. The owner passes them by hand, and every such task is listed. An attempt stopped by one is not a lap, because it never got to answer. Google Search, Amazon, Cambridge Dictionary and three other tasks run last for this reason.
7. **Judge.** Claude Sonnet 5.5, another family than the agent, with the prompt in [`judge/`](judge): the task, the answer and the last 5 screenshots. The first verdict counts. An answer that still says FAILED after its laps counts as failed without asking the judge.
8. **Our own faults** (power, network, our program): the task starts again, and it is declared.
9. **Numbers.** We will publish three: the first answer, the answer after the second look, and the final one after the laps. The headline is the final one.
10. **Practice.** We ran these tasks before (#87 and [#90](https://github.com/steel-dev/leaderboard/pull/90)), and we learned from it to improve our browser tools and the message. The message has no hint and no answer for any task.
11. **Versions,** frozen from the first task: Body 0.9.42, BodyTools 1.0214, Agents 1.2885, 53ON 1.0.145. If one changes, we will say from which task.

## Changes during the run

We stopped after 237 tasks, on 28 December, because our own browser tool had a fault. What changed, and from where:

- **Apple starts again, all 40 tasks**, whatever their verdict. When a page was scrolled at a browser zoom other than 100 %, our Body cut the screenshot in the wrong place and it came out blank. Our profile held apple.com at 80 %: 185 of 668 Apple pictures were blank, and none of 2,183 on the other five sites. The first Apple attempts and their verdicts will be published too. Google sites had the same problem waiting and had not run yet.
- **Versions:** Body 0.9.42 and Agents 1.2885 for tasks 1 to 237; from the Apple restart on, Body 0.9.44 and Agents 1.2885. It also stops waiting for page requests that never close: up to 25 seconds a step on BBC, lost time, not grades.
- **Hugging Face starts again too, the 10 tasks it had done**, whatever their verdict. Our Body went on waiting for requests that do not belong to the page being ready (a live channel that never closes on purpose, a worker, what the page being left still asks for) and answered "still loading" instead of giving the picture. It refused 25 of 62 pictures there, and one task was left with none. On ESPN and Google Maps it only cost time: all 83 tasks have their pictures, so they stay. Body 0.9.48 from here on.
- **Message:** the words "and the word FAILED" are gone from the restart on. They made the agent give up where the site itself says that something is not available.
- **Memory:** the harness memory starts new again at the restart, so nothing noted in the first Apple attempts can help the second.
- **One verdict set aside:** in two tasks the agent gave its answer in its reply message, and our reader took it as empty. The judge had graded one of those empty readings (Allrecipes--28). It was graded once on the real answer. No other verdict was touched.
- **Who saw the grades:** the owner and PokeBall, who runs the test, looked at the ten failed tasks to find the fault. The restart is by site, not by grade.
- **BBC:** after a few articles, a subscription notice covers the page. The agents never subscribed. They read the text that the page had already delivered.

## The last part, from 29 December

We stopped at 519 of 615 tasks to repair our browser tool, and go on now with the **96 that are left**. What is different for them, fixed before the first one:

- **Versions:** Body 0.9.54, BodyTools 1.0216, Agents 1.2887. Repaired since: Amazon pages froze while our tool read them, a press made during a freeze was lost, open dropdown menus did not appear in the screenshot, line breaks sent half a message in a chat, and an error from the model's provider ended a turn in silence.
- **Message** ([`message.txt`](message.txt)): one more sentence is gone, "If you cannot finish it, answer with what you have."
- **Own check instead of the second look** (rules 4 and 5). When a task ends, a fresh Qwen4 Max chat gets the task, the answer and the last five screenshots, with WebVoyager's own judge prompt ([`check.txt`](check.txt)). If it does not pass, the task starts again from zero, and the agent is not told why. Three runs at most; after the third, its last answer goes to the judge as it is.
- **Judge:** it grades these, and four more that were waiting, once, at the end.
- **BBC News--1 and Google Search--16** gave no final answer in the first part. Our program hid the reason: the model's provider refuses some page texts (`data_inspection_failed`). They run again with the rest.

**Google Flights** refused part of our requests today, and we do not know why. These 40 tasks run last, in one window for the first ones and in the three windows from 19:00 of 29 December on, with the same message and the same three runs at most. What is still refused counts as failed. We will show two numbers for them: how many passed at the first run, and at the end.

**Google Flights--4, 5 and 6** asked for 19 to 26 December, days that had passed before this run began; we missed them when we moved the Booking dates. Flights are not sold a year ahead, so they now ask for the same days of January 2027 ([`moved_dates_flights.json`](tasks/moved_dates_flights.json)). No. 6 had not run. No. 4 and 5 had run and failed: they keep that first verdict, and run again with the 16 below.

**The 16 tasks that the judge failed** (515 graded, 499 passed) run again with the repaired tool, all 16, in the same way. The same holds for the tasks that the judge fails in this last part: all of them run again, once more, in the same way. **We will always show both numbers side by side:** the first verdicts, and the result after running those 16 again.

Also to say: the model ran on three accounts of the owner, because two ran out of credits; the owner passed some human checks by hand, with the AI control switched off while he did it; and in five Amazon tasks one window had become narrower, so their screenshots are cut on the right.

A second run from zero was announced here on 29 December and stopped after 34 tasks. Nothing from it is used.

<sub>Ramon and Mema ([53on harness](https://github.com/53on/53on-harness))</sub>

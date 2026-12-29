# 53ON Harness with Qwen4 Max on WebVoyager: second run, conditions fixed before it

Published before the first task of this run. What happened in the first one is at the end.

1. **Tasks.** The same 615 tasks, in [`tasks/`](tasks) with their SHA-256: four Booking dates that had passed were moved to 2027 ([`moved_dates.json`](tasks/moved_dates.json)). All 615 count.
2. **Agent.** Three agents with Qwen4 Max (Alibaba API) in the 53ON Harness, one browser each. They use only their browser: no shell, files or other AIs. The harness memory is on, as it comes installed; it starts new, with nothing about these tasks, and the chat is cleared between tasks. They share the owner's normal browser profile, with his own sign-ins.
3. **Message.** The same for every task ([`message.txt`](message.txt)). It has no hint and no answer.
4. **Actions.** No working cap. Only a safety stop: 400 actions or six hours in one task.
5. **Own check, before the judge.** When a task ends, a fresh Qwen4 Max chat gets the task, the answer and the last five screenshots, with WebVoyager's own judge prompt ([`check.txt`](check.txt)). If it does not pass, the task starts again from zero with the same message. The agent is never told why. **At most three runs per task;** after the third, its last answer goes to the judge as it is.
6. **Our own faults** (our browser tool, power, network, our program): a second reviewer looks only for these, in every task. That task starts again and is listed with its reason. This reviewer does not decide whether an answer is right.
7. **Human checks.** The agent does not touch them. The owner passes them by hand, and every such task is listed. An attempt stopped by one is not a run, because it never got to answer. The Google sites run last.
8. **Judge.** Claude Sonnet 5.5, another family than the agent and its check, with the prompt in [`judge/`](judge): the task, the answer and the last five screenshots. **It works once, after all the tasks.** One verdict per task, and that verdict counts.
9. **What we will publish:** the judge's result, how many runs each task took, how many passed the own check at the first run, and every task run again for a fault of ours.
10. **Versions:** Body 0.9.54, BodyTools 1.0216, Agents 1.2887, 53ON 1.0.145. If one changes, we will say from which task.
11. **Practice.** We have run these tasks before ([#87](https://github.com/steel-dev/leaderboard/pull/87), [#90](https://github.com/steel-dev/leaderboard/pull/90) and the run below) and used what we learned to repair our browser tool.

## The first run, stopped on 29 December

Its conditions are in [the earlier commits](https://github.com/53on/webvoyager-qwen4max/commits/main). We stopped it after 519 of 615 tasks, because our browser tool still had faults that we wanted to cure first. The judge had graded 515: **499 passed and 16 failed.** Two more tasks gave no final answer, and 94 never ran. Nothing from that run is used in this one.

What we repaired since: Amazon pages froze while our tool read them; a press made during a freeze was lost; open dropdown menus did not appear in the screenshot; line breaks sent half a message in a chat; and an error from the model's provider ended a turn in silence.

<sub>Ramon and Mema ([53on harness](https://github.com/53on/53on-harness))</sub>

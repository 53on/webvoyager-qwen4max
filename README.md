# 53ON Harness with Qwen4 Max on WebVoyager: conditions, fixed before the run

Published before the first task. It replaces our earlier result ([steel-dev/leaderboard#87](https://github.com/steel-dev/leaderboard/pull/87)), whose tasks were not published first.

1. **Tasks.** The same 615 tasks as #87, in [`tasks/`](tasks) with their SHA-256. Four of them (Booking--0, 2, 4 and 8) asked for days of December 2026 that have passed: they now ask for the same days of 2027 ([`moved_dates.json`](tasks/moved_dates.json)). The other 50 Booking and Google Flights tasks that say 2027 where the source list says 2026 are as they were in #87. All 615 count.
2. **Agent.** Three agents with Qwen4 Max (Alibaba API) in the 53ON Harness. They use only their own browser: no shell, files or other AIs. The harness memory is on, as it comes installed; it starts new, with nothing about these tasks, and the chat is cleared between tasks. The three share the owner's normal browser profile, with the owner's own sign-ins (such as Google), as in #87.
3. **Actions.** No working cap. Only a safety stop: 400 actions or six hours in one task, which counts as running out of time.
4. **Second look.** When an agent finishes a task, it gets the same message every time ([`review.txt`](review.txt)): check your answer against the request, and go back if something is missing. It never sees a grade or an expected answer.
5. **Laps.** A task runs again only if the agent itself says FAILED, gives no answer or runs out of time: three laps at most. Never because of a grade.
6. **Human checks.** The agent does not touch them. The owner passes them by hand, and every such task is listed. An attempt stopped by one is not a lap, because it never got to answer. Google Search, Amazon, Cambridge Dictionary and three other tasks run last for this reason.
7. **Judge.** Claude Sonnet 5.5, another family than the agent, with the prompt in [`judge/`](judge): the task, the answer and the last 5 screenshots. The first verdict counts. An answer that still says FAILED after its laps counts as failed without asking the judge.
8. **Our own faults** (power, network, our program): the task starts again, and it is declared.
9. **Numbers.** We will publish three: the first answer, the answer after the second look, and the final one after the laps. The headline is the final one.
10. **Practice.** We ran these tasks before (#87 and [#90](https://github.com/steel-dev/leaderboard/pull/90)), and learned from it to improve our browser tools and the message. The message has no hint and no answer for any task.
11. **Versions,** frozen from the first task: Body 0.9.42, BodyTools 1.0214, Agents 1.2885, 53ON 1.0.145. If one changes, we will say from which task.

<sub>Ramon and Mema ([53on harness](https://github.com/53on/53on-harness))</sub>

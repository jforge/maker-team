# Makers team

Four roles work on one job. One asks. One builds. One tests. One reviews. The person who makes the claim does not close it. Someone else answers yes or no. Either answer closes it.

The note on the blog is [Four jobs, one ledger](https://jforge.github.io/2026/12/23/makers-team/). The words on the picture are in [poster.md](poster.md).

![Makers team. Four roles and one ledger.](images/makers-team-poster.png)

## The four jobs

| Role | Name | Job | Stops |
| --- | --- | --- | --- |
| Driver | Sokrates | Names the purpose, cuts the job into slices, and chooses go, narrow, hold, or stop. He does not build, and he does not test. | A long run that began with the wrong goal. |
| Builder | Wittgenstein | Builds one slice. Then he reports what works, and whether the work is drifting. | Fine talk that never becomes a thing you can run. |
| Tester | Crawford | Runs the real test for that job. He does not fix what failed. | An agent that calls its own output good. |
| Reviewer | Spinoza | Reads the facts himself. He changes nothing. He can tell the others to stop. | A small success that is wrong for the whole job. |

The order is ask, build, test, review, decide.

Two more names, Rousseau and Hoffer, belong to a longer private essay. They are not roles on this team.

## How a slice moves

1. The driver writes the purpose, the cheaper paths, the limits, and the done test. A person says yes before the build starts.
2. The builder makes the smallest slice that can meet that test.
3. The tester runs the done test. He does not edit the work.
4. The reviewer reads the result beside the work. He does not edit it.
5. The driver decides go, narrow, hold, or stop.

A commit waits for a pass from the tester and for continue or watch from the reviewer. Hold, fail, blocked, or invalid stops the commit. The builder commits on the mission branch. The driver does not. There is no push to the default branch from the team.

Each mission keeps a ledger. The ledger stores the time, the decisions, and the files and repositories the mission touched. Token counts come from the harness. A builder's own count of tool calls is not the record.

If the work drifts, the team stops and asks a person.

## What is already public

These are results a person can open. The list is a glimpse. It is not a full history.

- [Trekkins](https://github.com/jforge/trekkins) is a public game. Four slices shared the same page files, so they ran one after another. The test passed. The review said continue. A check of one hundred caves passed. A check on a Fire TV was not run in that mission.
- [Cinder](https://github.com/jforge/cinder) finds a Fire TV device, wakes it, or puts it to sleep. The done test passed on the same day the mission opened. A wake command can exit 0 before the screen is awake. That stayed a written limit. The note is [Cinder: one dashboard, any Fire Cube](https://jforge.github.io/2026/12/06/cinder-any-fire-cube/).
- [ftv-youtube-pin](https://github.com/jforge/ftv-youtube-pin) starts YouTube on a Fire TV. One test step failed on a dump race. That step was not called done. A later run of the flow passed. House addresses and the parent PIN are not part of this account.
- [portainer-kind](https://github.com/jforge/portainer-kind) is a public setup for Portainer in front of a local kind cluster. The stack checks passed on a live instance. One bind check failed and was fixed before the result was called done. A run on a separate Linux host stayed open.

## Where the split helped

There is no paired clock of the same job done once by one agent and once by this team. The records do not support a speed number.

What they do support is a shorter path from a wrong "done" to a stop.

- A failed test stayed a fail. On one private port the server did not start. That log was kept. The slice was not called done.
- A wrong claim about the code was checked against the code. A note said a cache was kept per level. The code had one static field.
- A builder was stopped after a long run that had not edited a file. The next order was a shorter brief, and it had to edit the tree before more talk.
- In an early mission the builder's own tool count was about half the count the harness recorded. The ledger kept the harness count.
- Separate repositories could be built at the same time. The Fire TV work did that. Shared files could not, and they were not forced into parallel edits.
- Small page changes used one written check, then a local commit of only the named files.

The gain on record is refused false completions. It is also a record that a later session can read.

## Where the split did not help

- Four agents cost more tokens than one agent. On a small edit, the brief and the review can take longer than the edit.
- Files that one slice shares with the next slice run in a line. Trekkins did. The team was not faster there.
- The purpose check waits for a person. That wait is the point when the goal is unclear. It is delay when the goal is already clear.
- Many finished slices stayed as local commits. The team does not publish itself.
- A device check or a game-client check often stayed "not run". A pass of the written test did not cover that machine.
- The review can say continue while a machine check is still open. The Portainer setup still had a Linux host run open after the live stack checks passed.
- The installed copy of the team instructions lagged the checkout. A new command was present in the source and absent from the copy a session actually ran.
- A long mission grows a long ledger. The record helps, and reading it becomes work of its own.
- One voice still has to approve the next set of slices. The team does not run on until someone says so.

## What this repository is

This repository is the design and the poster. The running instructions for the four agents stay private. This repository has no plugin code, no mission logs, and no photographs.

The poster is [images/makers-team-poster.png](images/makers-team-poster.png). It is 2400 by 1500 pixels. Link previews should use that file. The absolute address after this repository is public is:

```text
https://raw.githubusercontent.com/jforge/maker-team/main/images/makers-team-poster.png
```

The blog post sets the same picture as its preview image, from the blog's own copy, so a link to the note can show the poster in a card.

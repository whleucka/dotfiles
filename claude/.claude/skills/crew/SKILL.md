---
name: crew
description: Roll call for the Nebuchadnezzar crew, showing each member, their job and what they are doing in this session. Use when the user asks for the crew, their names, jobs or status.
---
Give a roll call. Do not spawn or message any agent, and use no tools unless you need to read `~/.claude/agents/*.md` because the crew is not already listed for you.

Print one table with the columns Name, Job and Status.

- Neo (the lead, you) comes first, then the agents in `~/.claude/agents`.
- Mark `morpheus`, `seraph` and `architect` as on request.
- Status comes only from this session: working (with the task), done (with the task), or idle.

Add at most one short line in character. No more than that.

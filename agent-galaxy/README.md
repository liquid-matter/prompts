# Your AI coding agents as a 3D galaxy (three.js + Claude Code logs)

A prompt that turns a Claude Code session with subagents into a 3D replay: every arm is one agent, every light is one tool call.

[All prompts](../README.md)

![A spiral of coloured lights around a glowing core](preview.jpg)

## Prompt

Paste it into Claude Code, on a computer where you have run a session with subagents.

```text
Turn my coding agents into a galaxy: one index.html with three.js and a small script that makes its data.
Data: newest session with subagents in ~/.claude/projects (JSONL). Per agent keep only a short name and, per tool call, time and tool name. Never prompts, code or file contents.
Fill the screen, saturated neon on black:
- each agent is one spiral arm in its own bright colour: angle = i/n*2pi + 2.9u, radius = 3.6 + 8.6u, u = order of its calls, quiet gaps cut
- every call stays on the arm as a big soft additive glow with a white-hot centre: read 1.1, run 1.9, write 2.7 units; new ones flash 4x
- 46 fading glows trail each star
- each call sends coloured tiles to the core; 2,000 of them swarm there in a ball of radius 3
- 1,700 dust grains tinted by arm
30 s replay, camera 35 away, 45 degrees up, slow orbit. Names first, then fade.
Space replays. Take screenshots at 5, 15, 30 s, fix what looks dim or cheap.
```

## Run it

Open `index.html` in Chrome. Space plays it again.

## Before you share it

The labels are your agents' names, and those can say what you are working on. Check them before you post a recording or put the page online.

## Made with

Claude Sonnet 5 in Claude Code, December 31, 2026: one prompt, 28 minutes, drawing a session of 31 agents. The picture shows that result.

- The galaxy in our video is tidier. It was made separately, over many rounds.
- With many agents some labels overlap or get cut off at the edge.
- It reads Claude Code's own log files. Their format can change.

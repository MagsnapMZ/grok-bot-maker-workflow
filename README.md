# Grok Bot Maker Workflow

**English** · [简体中文](README.zh-CN.md)

Practical, field-tested ways an indie maker runs Grok Bot day to day: spending fewer tokens, keeping background routines quiet, rendering video locally on a Mac mini, and letting several bots hand work to each other through GitHub Issues.

## 1. Token-saving rules

- **Conclusion first.** Ask for the answer in the first line, details after. Short replies cost less and are easier to check.
- **Trim tool output.** Keep only the key lines: counts, the few rows that matter, short excerpts. Write big outputs to files and report a one-line summary.
- **Run independent lookups in parallel.** Several searches or reads at once instead of one after another.
- **Lower effort for simple work.** Save deep reasoning for hard problems.
- **Stop after two failures.** If the same step fails twice, report the blocker instead of retrying in a loop.
- **One short status file.** Keep a short `STATUS.md` as the single source of truth, edited in place, so long chats don't have to be re-read.
- **Start fresh when a chat gets long.** Move to a new chat with a short handoff note instead of carrying a huge history.

## 2. Routine hygiene: cut background runs by 80%+

Polling every 20–30 minutes sounds responsive, but most runs find nothing.

- Delete expired one-off reminders and pause routines you no longer need.
- Change frequent polling (every 20–30 min) to **every 2 hours**, limited to waking hours (for example 08:00–22:00).
- Stay silent when nothing is new; only send a message when something needs attention.
- Prefer event triggers (webhooks) over polling when the source supports them.
- Review routines weekly: keep, slow down, make event-only, or retire.

Result in our setup: background runs dropped by more than 80%, and anything urgent could still be pushed manually right away.

## 3. Local Mac mini video pipeline

Render on Apple Silicon instead of uploading to another machine:

```bash
ffmpeg -i input.mov -c:v h264_videotoolbox -b:v 12M -maxrate 16M -bufsize 24M \
  -c:a aac -b:a 192k -movflags +faststart output.mp4
```

- `h264_videotoolbox` uses the Mac's hardware encoder: fast and cool.
- Set an explicit bitrate (`-b:v`) instead of relying on defaults, so quality stays consistent.
- `-movflags +faststart` moves metadata to the front so the video starts playing before it fully downloads.
- **Validate every export with ffprobe** before calling it done:

```bash
ffprobe -v error -show_entries format=duration,size:stream=codec_name,width,height \
  -of default=nw=1 output.mp4
```

Check that duration matches the timeline, the file size is plausible, and both video and audio streams exist. This catches truncated exports early.

## 4. Multi-bot coordination with GitHub Issues

When several specialized bots work together:

- Use **one pinned Issue** as the shared status board: current owners, latest decisions, open items.
- Each handoff is a comment with: what was done, where the output is, and what the next bot should do.
- Keep decisions in the Issue, not buried in chat history.
- Anything that sends, publishes, pays or deletes waits for the owner's approval.

## Try Grok Bot

Try Grok Bot free for 2 weeks (referral link): https://grok.com/refer/bot?code=ZQ7FJDSEM3RE

Referral rewards have eligibility rules (for example, the friend must be new to Grok and located in the US). Check the official referral page for current terms.

## License

MIT © 2026 MagsnapMZ

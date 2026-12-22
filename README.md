# Workday Conversation Partner

Plan a shift, work through a queue, and pick up where you left off. A small set of Markdown instructions for voice or text conversations. No server, calendar connection, or code execution required.

> **You** — I have twenty minutes before the team call. Help me start the review.
>
> **Partner** — Let's check the first requirement against the sample. Stop five minutes before the call and leave a note about the next unchecked requirement.

## Start in Claude

1. Create a project in a workspace approved for your work.
2. Copy the [project prompt](PROJECT.md) into the project instructions. It works by itself.
3. Start a chat in the project. If voice is enabled, try saying “Walk me through my day. I have a call at eleven and need to finish by four.”

For more detail, add the five [optional guides](skills/workday-conversation-partner/references) as project knowledge. If your workspace supports custom skills, you can instead upload the [skill ZIP](https://github.com/pizzacatz/workday-conversation-partner/releases/latest/download/workday-conversation-partner.zip). Use the release asset for skill upload. The GitHub source archive includes the entire repository.

## Try it

| Say | Expect |
| --- | --- |
| “Work through the queue in order until lunch.” | Start with the first actionable item and keep lunch protected. |
| “I lost half an hour. What still fits?” | See the revised plan and what needs to wait. |
| “I need to switch tasks.” | Keep a short return point in the chat. |
| “Draft the update.” | Review a draft before anything is sent. |
| “Wrap up my shift.” | Get a handoff to paste into the next conversation. |

## Use with a coding agent

Open this repository in an agent that reads [AGENTS.md](AGENTS.md) or [CLAUDE.md](CLAUDE.md). Both point to the same [skill](skills/workday-conversation-partner/SKILL.md). To integrate it elsewhere, preserve the skill directory and merge the relevant instructions into your existing configuration.

## Privacy and limits

Keep tickets, calendars, chat exports, and real handoffs out of this public repository and its issues. Follow your organization's rules for AI tools and voice transcription. Use fictional or redacted examples when testing.

These files provide conversation instructions only. The plan lives in chat unless an authorized integration saves it elsewhere. Access to live systems, reminders, and cross-chat memory depends on your setup.

Released under the [MIT License](LICENSE).

# Changelog

## 0.4.0

- Search results can now be resumed. Matching sessions and matching prompts
  previously carried no context value, so the sidebar menus — which are gated
  on it — never applied: there was no Resume button and no right-click menu on
  a search result. Session rows now get the full session menu; individual
  prompt rows get Resume and Open (but not Delete).
- Fixed the session detail view rendering nothing at all. It built a tree
  rooted at turns with a null parent, but no turn in a Claude Code log has one:
  every message links back through an attachment, system, or tool_result entry
  that is not itself parsed. The view now renders a flat, chronological log.
  Across 114 local sessions this restored 11,007 chat lines that had been
  invisible.
- The detail view no longer shows a blank pane for a non-empty session. The
  "No messages" placeholder was keyed on the parsed turn count rather than on
  how many turns were actually renderable.
- Added a Resume button to the session detail toolbar.
- Search now covers every session in scope. It was limited to the same capped
  set the tree renders (`maxSessions`, 50 by default), so older sessions could
  never match. Search also no longer re-reads log files: it reuses the prompts
  captured while building the session graph, which matters because session logs
  can exceed 100 MB.
- User messages whose content is a plain string (slash-command invocations)
  are now parsed instead of being dropped.

## 0.3.1

- Resume in Claude Code extension now detects when a session belongs to a
  different workspace folder and falls back to the terminal, instead of
  failing with "No conversation found with session ID".

## 0.3.0

- Token stats banner at the top of the sidebar: tokens used today and total
  tokens across the whole workspace, plus the session count.

## 0.2.0

- Sidebar tree view scoped to the current workspace.
- Automatic fork detection (via `logicalParentUuid`) — forks nested under their origin.
- Manual child sessions: start a new session linked under any parent.
- Resume a session in an integrated terminal or the Claude Code extension.
- Webview tree view with a recursive child-session panel (child-of-child).
- In-sidebar prompt search with keyword highlighting and auto-expanded results.
- Delete sessions with confirmation.
- Session titles taken from the first user prompt.

## 0.1.0

- Initial release.
- Session browser listing recent Claude Code sessions across all projects.
- Conversation tree view: user/assistant turns, tool calls, token counts.
- Live file-watcher updates.
- Search sessions by project name or working directory.

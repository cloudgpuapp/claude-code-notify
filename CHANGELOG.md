# Changelog

All notable changes to Claude Code notify are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

- Set `pushover.priority` to use one priority for both finished and needs-you notifications, or reset it to `default` to choose by event.

## [1.1.0] - 2026-12-01

- A Pushover channel: `claude-notify set pushover.token <app-token>` and `claude-notify set pushover.user <user-key>` turn it on, and `claude-notify test --channel pushover` tries it. A finished notification goes at normal priority and one that needs you at high priority (Pushover's `1`, which sounds through the device's quiet hours). The title is cut to 250 characters, and the message keeps its lines and is cut to 1024, Pushover's limits. Both values live in your user settings only, are masked by `claude-notify status`, and are removed from the text of any error. `pushover.url` points the channel at another server, for a test. Contributed by [@Aaqibhafeezkhan](https://github.com/Aaqibhafeezkhan) in [#4](https://github.com/nrzz/claude-code-notify/pull/4), for the good first issue [#3](https://github.com/nrzz/claude-code-notify/issues/3).
- What was checked against Pushover itself, and what was not: the request was compared with Pushover's API reference, and one real request with a made-up token was refused by Pushover's server as an invalid token, which the tool reported. No notification went through a real account, so its arrival on a device is not seen yet; [#5](https://github.com/nrzz/claude-code-notify/issues/5) asks anyone who uses Pushover to confirm it. The README says both.
- README: the test count is 349 (it said 342), and the settings table keeps the ntfy rows together.

## [1.0.1] - 2026-10-04

- Renamed the plugin, because Anthropic's plugin directory already has plugins called notify and claude-code-notify: it is `nudge` now. If you installed it as `notify`, uninstall that and install `nudge`; your settings are unchanged. `init` still recognises the old name from this tool's own marketplaces, and a plugin called notify from anywhere else is no longer mistaken for this one.
- An icon for the plugin's listing in Anthropic's plugin directory, the listing's links in `plugin.json`, and a Privacy section in the README: what a notification holds and where it goes.
- README: corrections from an audit of every claim against the code, and Node 18 in CI.

## [1.0.0] - 2026-10-04

- First release: terminal notifications through Claude Code itself (OSC 9, OSC 777, title, bell), native desktop toasts, ntfy, Slack, Discord and Teams webhooks and a custom command; turns under 30 seconds stay quiet; quiet hours, mute and a rate limit; a plugin.

[1.1.0]: https://github.com/nrzz/claude-code-notify/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/nrzz/claude-code-notify/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nrzz/claude-code-notify/releases/tag/v1.0.0

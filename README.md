# Focus Clock

A small, offline browser timer for focused work and breaks. No account, server, build step, or dependencies are required.

## Quick start

Download the repository with Code > Download ZIP, extract it, and open index.html in a modern browser with JavaScript enabled.

Choose a preset or enter 1 to 180 minutes, then select Start. Pause stops the countdown temporarily; Reset returns to the chosen duration.

## How it works

The ring shows elapsed progress and the tab title shows remaining time. The countdown uses a system-clock deadline, so it can catch up when the tab is in the background.

The timer lives only in this tab. Closing or reloading it resets the session. Completion is shown in the page; this version does not play an alarm or send a notification.

## Development

The app is contained in index.html. Edit it and reload the file in a browser to try changes.

## License

MIT. See [LICENSE](LICENSE).

# Skyblock Client: iPhone build

This repo only holds the steps that build and test Skyblock Client for iPhone. The app's code isn't here.

## Set up (once)

1. On GitHub: your picture › **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**.
2. **Repository access:** only the app's own repo. **Permissions:** Contents, **Read-only**.
3. In this repo: **Settings › Secrets and variables › Actions › New repository secret**, named `SOURCE_TOKEN`, with that token.

Optional secrets, only used for the `.ipa`: `CRASH_WEBHOOK_URL`, `CHATLOG_WEBHOOK_URL`, `FEEDBACK_WEBHOOK_URL`, `FORUM_API_KEY`, `FORUM_OAUTH_CLIENT_ID`.

## Run

**Actions › iPhone app › Run workflow.** It never starts by itself.

- It opens the app in Apple's iPhone Simulator and taps through it. Pictures and reports go to the release **ios-test**.
- With **Also make the .ipa** ticked, the `.ipa` goes to **Releases** too, but only if the app opened and stayed open.

The `.ipa` has a placeholder signature: install it with AltStore, Sideloadly or TrollStore.

Everyone can see this repo's runs and releases.

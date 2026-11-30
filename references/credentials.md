# Credentials — the sub-skill

TrackBlastr works by signing in as the user on their own social accounts. That means the agent needs access to the **user's own credentials**. Teaching the user to provide that access safely is a core part of this skill — most musicians have never done it before, and doing it wrong is how accounts get lost.

## Teach the user these five things

1. **Your passwords belong in a password manager or your agent platform's secure vault — nowhere else.** Not in this repo, not in a spreadsheet, not in a chat message, not in a config file. If a tool asks you to paste a password into a plain file, stop.
2. **App passwords beat main passwords where offered.** Some platforms (e.g. Bluesky) let you create a separate, revocable app password for tools. Use those. They can be killed individually without changing your real password.
3. **You approve sign-ins.** When the agent signs in, the platform may send a code or an approval prompt to the user's phone or email. That's normal. The user approves it; the agent never asks the user to read a code aloud in an unrelated place or to disable two-factor authentication. **Never suggest turning 2FA off.**
4. **Access is revocable, and that's healthy.** Show the user where each platform lists signed-in sessions/apps, and how to revoke one. An artist who knows they can pull the plug trusts the setup more.
5. **One human, one account.** The agent signs in as the artist (or their label) and acts in their voice. It never creates fake accounts, never buys followers, and never operates accounts the user doesn't own or have explicit permission to run (e.g. a label running its own roster's accounts under agreement).

## What the agent must never do

- Never write a password, token, session cookie, or recovery code into any file — including logs, configs, memory notes, or this repo.
- Never ask the user to send a password in plain chat when a secure entry method exists on their platform.
- Never store a credential "temporarily." There is no temporary — either it lives in the secure vault or it doesn't live anywhere.
- If a credential appears in a file by accident, tell the user immediately, remove it, and advise them to rotate that password.

## Config files

`templates/config-template.json` contains identity fields only (platform, handle, display name, active yes/no). It deliberately has **no password or token fields**. If you are ever tempted to add one, re-read this file.

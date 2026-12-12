# Security and Privacy

This document describes the security and privacy approach of NightShot. It is not an independent security audit or certification.

## Implemented

- **Row Level Security on every table.** Each user can only read and change what the rules allow; access is enforced by the database.
- **Private by default.** Nights, photos and spending are only visible to the owner unless they choose to share with friends.
- **Clear audiences.** Each night has a single "who sees this" control; plans can be limited to invited friends.
- **Non-friends see numbers only.** Public profile information is limited to aggregate statistics.
- **Blocking and reporting.** Blocking removes the friendship and hides content in both directions; reports are write-only.
- **Account deletion.** Deleting an account removes the user's data and stored photos.
- **Sign out on all devices.**
- **No secrets in the client.** Only the public (anon) key is shipped; service-role keys are never used in the app.
- **Tested access boundaries.** Database changes are verified with separate test identities (owner, friend, stranger, blocked user) before release.

## Principles

- Never commit secrets, passwords, private keys, access tokens, or production credentials.
- Collect only data necessary for the feature.
- Avoid exposing real user data in screenshots, demos, issues, or documentation.
- Review dependencies and permissions before releases.

## Before public launch

- Age confirmation and an appropriate store age rating.
- Privacy policy and data export.
- Moderation workflow for reports.
- Review of logs and analytics for accidental personal-data exposure.

# Architecture Overview

## Technology stack

- Expo / React Native (Expo SDK, native builds)
- Expo Router
- TypeScript (strict mode)
- Supabase Auth, Database (Postgres), Storage and Realtime
- AsyncStorage

## High-level responsibilities

| Technology | Role |
|---|---|
| Expo / React Native | Mobile application runtime and UI |
| Expo Router | Screen structure, navigation and deep links (invites, password recovery) |
| TypeScript | Typed application code |
| Supabase Auth | Email/password and Google sign-in (PKCE), password recovery |
| Supabase Database | Persistent data, protected by Row Level Security |
| Supabase Storage | Private photo and avatar storage |
| Supabase Realtime | Live updates for feed activity, comments and notifications |
| AsyncStorage | Session persistence and local drafts |

## Design approach

- **Security in the database, not only in the app.** Access rules (who can see a night, a photo, a comment or a plan) are enforced by the database itself, so the client cannot bypass them.
- **Server-generated notifications.** Notifications are created by the backend when something happens, never by the client.
- **Schema as versioned migrations.** The database evolves through incremental, idempotent migration files.
- **Pure, tested logic.** Statistics, filters, recaps and medals are plain functions covered by unit tests.

## Architecture boundary

This document is intentionally high-level for portfolio purposes. It does not publish private source code, environment values, database credentials, production URLs, security policies, or internal implementation details.

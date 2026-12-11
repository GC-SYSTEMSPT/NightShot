# Security and Privacy Principles

This document records intended security and privacy principles. It is not a security audit or certification.

## Principles

- Never commit secrets, passwords, private keys, access tokens, or production credentials.
- Keep Supabase service-role keys out of client applications.
- Apply and test Row Level Security (RLS) for data that belongs to individual users.
- Validate access to private photos and storage objects.
- Collect only data necessary for the feature.
- Make the audience of shared content clear to users.
- Avoid exposing real user data in screenshots, demos, issues, or documentation.
- Review dependencies and permissions before releases.

## Before launch

- Review Supabase RLS policies and storage rules.
- Test access boundaries using separate test accounts.
- Check account deletion and data retention flows.
- Check logs and analytics for accidental personal-data exposure.
- Review privacy notices and applicable legal obligations.

No claim is made here that these controls have already been independently verified.

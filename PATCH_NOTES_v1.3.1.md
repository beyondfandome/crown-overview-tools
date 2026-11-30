# v1.3.1 — Strategic movement
- Based on v1.3.0. No world migration.
- Route steps batch-update commander and eligible attached army token positions and movement flags, without animation or the old intermediate reconciliation check.
- Both commander ID fields recognized; resolved sieges no longer count as active sieges for following. Detached/embarked armies remain excluded.
- Log completed route steps even if a later step is stopped. Existing interception penalties and GM encounter acknowledgement retained.
- Route placement can search the destination geometry when a preferred point fails; uses padded scene bounds.
- Fight Club and manual character location sync retained.
- Live multiplayer verification required; does not repair already separated units or previously spent movement.

# NPD Leagues

This is the hosted-app foundation for National Pastime Dynasty: a replacement
for the Starting Rotations spreadsheet and timestamped ProBoards posts.

The Next.js application has an invitation-only Supabase login, server-verified
owner/commissioner roles, protected portal routes, public rotation-board route,
and a database migration designed around the league's immutable pitching audit
trail. The existing pitching-rule engine remains framework-independent so the
same logic can power submissions, commissioner review, scheduled MLB checks,
and notifications.

## Local development

```bash
pnpm install
pnpm dev

# Kotha Ledger

A tracker for audio transcription work: batches, approval status, earnings in INR, USDT and BDT,
working days, and a notebook for review mistakes. The whole app is `index.html`. There is no build step.

## Put it on GitHub Pages
1. Create a repository and upload `index.html` and `README.md`.
2. Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.
3. Open the link GitHub shows after a minute or two.

Your entries stay in your browser, not in the repository. A public repository exposes only the app code.
Never commit your backup `.json` or CSV files.

## Sync between phone and laptop (optional, Supabase)
1. Create a project at supabase.com.
2. In the SQL editor, run:

```sql
create table public.tracker_state (
  user_id uuid primary key default auth.uid() references auth.users on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null default now()
);
alter table public.tracker_state enable row level security;
create policy "own row" on public.tracker_state for all to authenticated
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant select, insert, update on public.tracker_state to authenticated;
```

3. Authentication > Users > Add user (your email and a password, auto-confirm).
4. Turn off new sign-ups in the Authentication settings, since this is only for you.
5. In the app: Money and data > enter the project URL, the publishable (anon) key, email and password.

Never put the `service_role` / secret key in the app.

## How the money is worked out
- INR = paid length in hours x rate per audio hour
- USDT = INR / (INR per 1 USDT)
- BDT = USDT x (BDT per 1 USDT) x (1 - fee %)

Each batch keeps the rates it was added with. Recording a payment stores what actually reached you.

## Before selling it
This version is built for one person. Selling it needs sign-up, a row per batch and audio in place of
one saved blob, payment handling and a privacy policy.

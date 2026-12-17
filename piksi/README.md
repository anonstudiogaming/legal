# Piksi pages

Public pages for **Piksi** (`com.assafelal.dice`), served at `https://anonstudiogaming.github.io/legal/piksi/`.

| Page | Used for |
| --- | --- |
| `privacy.html` | App Store Connect Privacy Policy URL, and Settings → Privacy in the game |
| `support.html` | App Store Connect Support URL, and Settings → Support |
| `delete-account.html` | Account deletion without the app (App Review 5.1.1(v)) |

**These pages must change whenever the game's data use changes**: a new analytics event type, a new
identifier, a new service that receives data, a change to accounts or cloud save, or a change in
retention. Update the page (and its effective date) in the same release, before that build goes to
review, and update the App Privacy label in App Store Connect to match.

Written 2026-12-17 against the v1 plan in `dice-v4/.temp/2026-12-17-appstore-prep/audit.md`: anonymous
usage and error reports to our own Supabase project (eu-central-1), optional Sign in with Apple cloud
save, in-app Delete account with Apple token revocation. If a release ships without accounts, the
account sections must be removed or the account feature must ship first.

## Support email placeholder

The address is not chosen yet. Each page shows it in exactly one spot, marked `SUPPORT_EMAIL`:

```
grep -rn SUPPORT_EMAIL piksi/
```

Replace each `<span class="placeholder" data-placeholder="SUPPORT_EMAIL">…</span>` with a `mailto:` link.

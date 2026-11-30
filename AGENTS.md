<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Account architecture
- Keep account state in one root AuthProvider with one identity-change subscriber, so headers and pages agree on sign-in state.
- Use managed email OTP verification and an auth lifecycle trigger for private profiles; never issue app-generated codes or store passwords.
- Chat and the device-local offline library remain public; adding account screens must not gate existing functionality.

## Rewarded credits
- Keep credit mutations server-only and atomic; verify wallet ownership before spending or granting to prevent forged balances.
- Isolate preview/test wallets from live wallets, and grant live ad rewards only after Google's signed SSV callback to prevent client-side reward forgery.
- Keep credit validation schemas browser-safe and import server-only wallet helpers inside server function handlers to preserve the bundle boundary.

## Android frontend architecture
- Package the primary Capacitor UI as local static client assets; keep AI, authentication, and credit secrets and operations on Lovable Cloud.

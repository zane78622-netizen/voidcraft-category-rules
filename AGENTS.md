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

## Regulament (rules)
- Rule text lives in `src/data/regulament.ts`, generated from the owner's Google Sheet (one tab per category); regenerate from the sheet instead of rewording by hand, so the site never drifts from the official rules.
- Categories are pages at `/regulament/$categorie`; per-category icon and colour come from `src/components/regulament/category-style.ts` via the `--cat` variable, so adding a category is a data entry plus one look entry.
- The rules pages wrap their content in `RulesShell` because `__root.tsx` has no shared header (home, auth and panel each draw their own chrome); keep it that way so the panel's sidebar layout is not affected.

## Data and sign-in
- Database and sign-in run on Lovable Cloud with the schema ported from the original VoidCraft project; ranks and permissions are checked in the database (`has_perm`, `rank_weight`, RPCs), never in the browser, so the panel only hides what the database would refuse anyway.

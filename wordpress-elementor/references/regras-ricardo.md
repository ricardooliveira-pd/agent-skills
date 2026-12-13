# Regras do Ricardo para WordPress / Elementor

Movidas do CLAUDE.md global, texto sem alterações.

## Standing Rules / Project Setup

Todo projeto WordPress usa MCP configurado no `.mcp.json`. Preferir OAuth; usar senha de aplicativo só se o site não aceitar, e nunca copiá-la para `CLAUDE.md`, guias ou scripts. Confirmar que o MCP está ativo antes de começar.

---

## MCP Configuration

- MCP servers must be configured in `.mcp.json` (not `.claude.json`) at the project root — this is the format recognized by Claude Code for project MCP
- Always start Claude Code from the project folder, not home directory, so project-specific MCP servers (elementor-mcp, WordPress) load correctly
- After modifying MCP config or permissions in settings.json, a session restart is required
- If an MCP call returns 401/404, check the auth and endpoint first (OAuth user, production vs staging URL). Do not assume the feature is missing.
- Known MCP limits: it cannot create redirects or write protected Yoast fields (noindex, meta). Say so early and give the user the exact values to enter by hand.

---

## Elementor

- When editing Elementor carousels, always keep the `elements[]` array and `carousel_items[]` array in sync — never write `_elementor_data` via REST API; use the elementor-mcp tools so changes persist reliably
- For CSS fixes inside Elementor widgets, apply offsets via `padding-top` (or clamp padding) directly on the widget — `scroll-margin-top` and standalone-preview approaches do not work in Elementor's rendered context
- Build with native Elementor widgets and the existing card/section templates. Never wrap a layout in a single HTML widget unless asked.
- When a change applies to a page, also apply it to every sibling page and language version (PT/EN/ES, e.g. 6721/6723/6725, 13522 + EN + ES). List the affected page IDs before editing.
- Widget IDs change between versions, so re-fetch element settings before every update.
- WordPress strips inline styles. Put CSS in the widget's custom CSS field.
- After every live change, verify it in the browser on desktop AND mobile (check horizontal overflow and empty gaps). Confirm drafts with a visual preview.

---

## WordPress / Elementor Workflows

- Sempre ativar a skill `/wordpress-elementor` no início de qualquer sessão com elementor-mcp, antes da primeira chamada MCP — ela contém regras críticas (ex: fix de desync do `carousel_items` no nested-carousel) que não estão duplicadas aqui; sem a skill ativa, erros silenciosos acontecem
- Prototipar em HTML local (seguindo o design system do projeto) → aprovação de Ricardo → só então implementar no Elementor. Nunca pular direto para o MCP
- Antes de criar qualquer seção/container/card/widget do zero, checar `list-templates` (ou memória/vault do projeto) por um template salvo equivalente — reutilizar em vez de recriar com estilos hardcoded
- Ao reportar um elemento/widget desconhecido para Ricardo, descrever visualmente (o que aparece, posição na página, tipo de widget) — nunca só pelo ID, que é opaco para quem trabalha no editor visual
- Nunca usar REST `wp/v2/pages` para atualizar widgets Elementor — o WP retorna 200 e atualiza `modified`, mas o Elementor ignora o meta ou serve do cache próprio; usar sempre `update-widget` do MCP
- WordPress timestamps are stored in UTC; always convert from local timezone (BRT/UTC-3) before writing `_wcs_timestamp` or similar meta fields
- For event/exhibitor brand updates, ALWAYS read the full briefing document before starting; confirm item count vs. briefing before executing
- When adding new exhibitor brands, do NOT create new categories — reuse existing taxonomy
- Native Elementor scroll animations cannot be reliably set via MCP; document and skip rather than retry — review this rule every 15 days as the MCP connector may evolve
- Before any MCP write operation, present a numbered edit plan listing every affected page (post_id), widget (element_id), and the specific change — then wait for Ricardo's explicit approval before executing
- MCP write operations require valid WordPress Application Passwords and an unexpired nonce. If writes fail, check Application Passwords first and reconnect the elementor-mcp server rather than attempting curl/REST API workarounds

---

## Known Environment Constraints

Before editing or downloading images on WP sites behind Cloudflare, expect direct REST API / image downloads to be blocked — verify access first and fall back to manual upload rather than retrying curl workarounds.

---

## MCP Recovery

Reference for diagnosing and restoring elementor-mcp write operations. Run this checklist whenever MCP stops writing to a WordPress site.

### 1. Application Password filter — the #1 silent killer

WordPress requires this filter active for MCP auth. Theme updates silently remove it from `functions.php`.

**Preferred: mu-plugin (survives all updates)**
```php
// wp-content/mu-plugins/enable-application-passwords.php
<?php
add_filter( 'wp_is_application_passwords_available', '__return_true' );
```

**Fallback: child theme (when no SSH/SFTP to mu-plugins, e.g. Hostinger)**
```php
// hello-elementor-child/functions.php
add_filter( 'wp_is_application_passwords_available', '__return_true' );
```

> WPCode / snippet plugins do NOT work for this filter — they load too late in the WP boot sequence.

### 2. Application Password setup steps

1. WP Admin → Users → your admin user → **Application Passwords** section
2. Enter a name (e.g. `claude-mcp`) → click **Add New Application Password**
3. Copy the generated password immediately (shown only once)
4. Base64-encode `username:password` → use in `.mcp.json` `Authorization: Basic <base64>`
5. Verify auth works:
   ```bash
   curl -s -H "Authorization: Basic <base64>" \
     "https://site.com/wp-json/wp/v2/users/me"
   ```
   Expected: JSON with your user data. If `rest_not_logged_in` → password revoked or expired.

### 3. Diagnostic checklist — run when writes fail

```
[ ] 1. Application Password filter active?
      Check mu-plugin exists OR child theme functions.php has the filter.
      After theme update → re-verify.

[ ] 2. Application Password valid?
      curl -s -H "Authorization: Basic <base64>" \
        "https://site.com/wp-json/wp/v2/users/me"
      → must return JSON, not rest_not_logged_in or HTML challenge page.

[ ] 3. .mcp.json credentials match?
      Confirm base64 in .mcp.json matches the active Application Password.
      Regenerate if in doubt — old passwords may have been revoked.

[ ] 4. MCP session expired? (HTTP transport bug)
      Claude Code bug: MCP HTTP sessions expire after 1 tool call.
      Fix: Elementor → Settings → Advanced → enable "Editor Loading Method".
      Workaround: /mcp reconnect before each call, or use batch-update.

[ ] 5. OAuth 404 on HTTP-type MCP?
      type: "http" in .mcp.json triggers OAuth discovery.
      WordPress returns HTML 404 for /.well-known/oauth-authorization-server.
      Fix: use type: "stdio" with local proxy, or direct REST API via curl.

[ ] 6. Cloudflare / WAF blocking REST API?
      curl to /wp-json/wp/v2/pages/ID returns 403 + challenge page.
      MCP endpoint usually bypasses (POST to /wp-json/mcp/elementor-mcp-server).
      If blocked: whitelist the IP or use Cloudflare page rule.

[ ] 7. Cache hiding changes after successful write?
      MCP writes to published data but does NOT regenerate Elementor CSS.
      After style changes: Elementor → Tools → Regenerate CSS Files.
      If LiteSpeed: LiteSpeed Cache → Purge All.
      If Cloudflare: Cloudflare → Purge Cache.
      Use "Regenerate CSS Files" (light) not "Regenerate All" (causes 504).

[ ] 8. Plugin version bugs?
      update-atomic-widget: broken in v2.0.1 → use update-widget instead.
      add-div-block: same save_page_data bug → use add-container as wrapper.
      add-custom-css on kit: NEVER — destroys custom_colors/custom_typography.
      update-page-settings: NEVER for arbitrary saves — overwrites entire meta.
```

### 4. Destructive operations — never use via MCP

| Operation | Risk | Safe alternative |
|---|---|---|
| `add-custom-css` on kit (post_id 5) | Zeros `custom_colors` + `custom_typography` | WPCode plugin or child theme CSS |
| `update-page-settings` (any page) | Overwrites entire `_elementor_page_settings` | Each MCP op auto-saves; no manual save needed |
| `update-atomic-widget` (v2.0.1) | `save_page_data` type error | `update-widget` with `$$type` format |
| `add-div-block` | Same save bug | `add-container` (legacy) as wrapper |

### 5. Efficiency rules for write sessions

- Map ALL elements to change in one pass before editing — including duplicates
- Group edits on the same `post_id` into `batch-update` (confirmed up to 11 ops/call)
- Verify via `get-element-settings(post_id, element_id)` — never re-dump entire page
- `__globals__` object is replaced wholesale on `update-widget` — always read existing globals first, merge, then write

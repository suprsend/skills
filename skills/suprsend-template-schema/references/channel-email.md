# Email Content Schema

For variants with `channel: "email"`.

**Schema URL:** `https://schema.suprsend.com/template/v2/channel/email_schema.json`

## Top-level fields

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| $schema | string | No |  |
| templating_language | string | No |  |
| from_name | string | No |  |
| from_address | string | No |  |
| extra_to | string | No |  |
| cc | string | No |  |
| bcc | string | No |  |
| reply_to | string | No |  |
| subject | string | Yes |  |
| body | any | Yes |  |
| headers | array | No | Optional per-message email headers for Gmail/Outlook threading. Only In-Reply-To and References are allowed, at most once each. Name and value are required and must not be blank. Values are Handlebars template strings, same as subject, at most 900 characters. |

`subject` and `body` are required. `templating_language` is fixed to `handlebars` — use `{{ variable }}` and standard Handlebars helpers inside string fields. Keep `{{ }}` in the HTML (safe by default). `subject`, `preheader` and the plain-text part aren't HTML, so escaping isn't needed there: use `{{{ variable }}}` (`{{ }}` would deliver `O&#x27;Brien`).

## Custom headers

`headers` is an optional array for email threading. Only two header names are allowed, each at most once: `In-Reply-To` and `References`. Set them so related emails thread together in Gmail and Outlook.

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Allowed header name. Only In-Reply-To and References. |
| value | string | Yes | Required, non-blank Handlebars template string for the header value, at most 900 characters. Must not contain CR or LF. In-Reply-To is one message id in angle brackets, for example <message-id>. References is one or more message ids in angle brackets, separated by spaces, for example <message-id> <message-id>. |

- `value` is a Handlebars string like `subject` (max 900 characters, single line, not blank). It isn't HTML, so use `{{{ variable }}}`.
- `In-Reply-To` takes one message id in angle brackets. `References` takes one or more message ids in angle brackets, separated by spaces.
- Any other header name fails schema validation. Set sender, reply-to and subject through their own fields.

```json
"headers": [
  { "name": "In-Reply-To", "value": "<ticket-{{{ ticket_id }}}@acme.com>" },
  { "name": "References", "value": "<ticket-{{{ ticket_id }}}@acme.com>" }
]
```

## Body

`body` is an object whose shape depends on its `type`:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| type | string | Yes |  |
| raw | any | No |  |
| designer | any | No |  |
| plain_text | any | No |  |
| email_markup | string | No |  |
| preheader | string | No |  |

### `type` values

- `raw`
- `designer`
- `plain_text`

- `designer` — content authored in the dashboard's drag-and-drop (Unlayer) editor; serialized HTML + editor state.
- `raw` — hand-authored HTML (with optional fallback text). **Use this when you author email content as JSON.**
- `plain_text` — text-only email.

`preheader` and `email_markup` sit on `body` (not inside `raw`/`designer`) and are applied only to `raw` and `designer` bodies — they're discarded for `plain_text`. At send time they're injected into the rendered HTML:

- `preheader` → a hidden `<div>` inserted right **after the opening `<body>` tag**.
- `email_markup` → a `<script type="application/ld+json">` inserted right **before `</head>`**.

If the HTML has no `<body>` tag (or no `</head>`), the preheader (or markup) is **silently dropped** — always send a full `<html><head></head><body>…</body></html>` document when you use them.

### `designer` body

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| html | string | Yes |  |
| text | string | No |  |
| design_json | object | No |  |
| display_conditions | array | No |  |
| merge_tags | array | No |  |

`html` is required. Only `html` and `text` are rendered and sent; `design_json`, `merge_tags` and `display_conditions` are editor state for the drag-and-drop editor and are ignored at send time. **Don't hand-write `design_json`** — a made-up value breaks the visual editor for that variant. To create email content from JSON, use a `raw` body; when editing a variant built in the visual editor, leave `design_json` / `merge_tags` / `display_conditions` untouched.

`merge_tags` entries (editor state):

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| id | string | No |  |
| before | string | No |  |
| after | string | No |  |
| expression | string | No |  |

### `raw` body

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| html | string | Yes |  |
| text | string | No |  |

### `plain_text` body

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| text | string | Yes |  |

## Examples

### Plain text email

```json
{
  "subject": "Welcome, {{{ first_name }}}",
  "body": {
    "type": "plain_text",
    "plain_text": { "text": "Thanks for joining Acme." }
  }
}
```

### Raw HTML email

```json
{
  "subject": "Your receipt #{{{ order.id }}}",
  "from_name": "Acme Billing",
  "from_address": "billing@acme.com",
  "reply_to": "support@acme.com",
  "body": {
    "type": "raw",
    "preheader": "Order summary attached",
    "raw": {
      "html": "<!DOCTYPE html><html><head><meta charset=\"utf-8\"></head><body><h1>Thanks for your order</h1><p>Total: {{ order.total_formatted }}</p></body></html>",
      "text": "Thanks for your order. Total: {{{ order.total_formatted }}}"
    }
  }
}
```

The HTML is a full document so the `preheader` has a `<body>` tag to attach to. `from_address` / `reply_to` take effect only with your own email vendor (see the verified behaviour list below).

## Designing a responsive, cross-client email (`raw` body)

When you author a `raw` HTML email as JSON you get **no visual preview** — the HTML has to be responsive and render across clients *by construction*. A good-looking render in one previewer does **not** mean it works in Gmail, Outlook, or on a phone. Follow the rules below and start from the skeleton.

### Rules that decide whether it works

- **Single column, fluid width.** Put `style="width:100%; max-width:600px"` on the content table. **Never use a fixed `width:600px` (or `width="600"` on the table) as the only width** — it overflows on phones (a ~600px email on a ~375px screen) and forces the client to zoom out, shrinking the text. `max-width` lets it shrink to the screen.
- **Tables for layout, inline CSS only.** Gmail strips `<style>` blocks and Yahoo rewrites classes, so put every *layout* style inline. The fluid-hybrid pattern needs no `@media` query; the one exception is the optional dark-mode media query in `<head>` (see Dark mode).
- **Web-safe fonts only.** Arial, Helvetica, Georgia, Tahoma, Verdana, Times New Roman. Custom and Google fonts fall back to system defaults everywhere except Apple Mail.
- **Readable type.** Body 14–16px (never below 14), headings 22–28px, `line-height` ~1.5, dark text on a light background.
- **One bulletproof CTA.** Build the button as a table cell with `bgcolor` plus a padded `display:inline-block` anchor (see the skeleton). Keep the tap target ≥ 44px tall, use one primary CTA, and label it with an action verb and outcome ("Open workspace", "View receipt").
- **Images.** Always set `alt` text (clients block images by default) and `style="display:block; max-width:100%; height:auto; border:0;"` so they scale down on mobile. Reference a **public https URL** — never a `data:` URI (Gmail and Outlook block them) and never a local path. Keep the whole email under ~100KB; Gmail clips above ~102KB.
- **Full document + preheader.** Always emit `<html><head></head><body>…</body></html>` so `preheader` and `email_markup` have tags to attach to. Make the hidden preheader `<div>` the first element inside `<body>`.
- **Footer + unsubscribe.** Small muted text with a working unsubscribe link: `{{{$hosted_preference_url}}}` (CAN-SPAM / GDPR).
- **Check feature support before you rely on it.** This guide covers the common traps, but email CSS/HTML support is broad and uneven. For any feature you are not sure every target client supports, treat [Can I Email](https://www.caniemail.com/) as the authority — prefer the widely-supported option and a table-based, inline-styled fallback. When in doubt, degrade gracefully rather than depend on something a major client drops.

### Outlook on Windows (the client that breaks layouts)

Outlook for Windows renders with Word's engine: it **ignores `max-width` and `border-radius`**, and `<div>` layouts are unreliable. To keep Outlook at a fixed 600px while every other client stays fluid, wrap the content table in an **MSO "ghost table"** — a `<table>` inside `<!--[if mso]>` conditional comments that only Outlook sees:

```html
<!--[if mso]><table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0"><tr><td><![endif]-->
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="width:100%; max-width:600px;">
  … your content …
</table>
<!--[if mso]></td></tr></table><![endif]-->
```

Outlook reads the fixed-600 ghost table and ignores the fluid `max-width` one; Apple Mail, Gmail, Yahoo, and phones ignore the MSO comments and use the fluid table. Rounded corners still render square in Outlook — that is acceptable graceful degradation, so never rely on `border-radius` for meaning.

### Complete responsive skeleton (copy it, then fill the content cells)

```html
<!DOCTYPE html>
<html lang="en" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <title>Your workspace is ready</title>
</head>
<body style="margin:0; padding:0; background-color:#f2f4f7;">
  <div style="display:none; max-height:0; overflow:hidden; mso-hide:all;">{{workspace_name}} is ready — invite your team.</div>
  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#f2f4f7;">
    <tr>
      <td align="center" style="padding:24px 12px;">
        <!--[if mso]><table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0"><tr><td><![endif]-->
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="width:100%; max-width:600px; background-color:#ffffff; border-radius:12px; font-family:Arial,Helvetica,sans-serif;">
          <tr>
            <td style="padding:32px 32px 8px;">
              <img src="{{$tenant.logo}}" alt="{{default $tenant.name "Acme"}}" height="26" style="height:26px; display:block; border:0;">
            </td>
          </tr>
          <tr>
            <td style="padding:24px 32px 8px;">
              <h1 style="margin:0; font-size:24px; line-height:32px; color:#101828; font-weight:bold;">Your workspace is ready, {{first_name}}</h1>
            </td>
          </tr>
          <tr>
            <td style="padding:8px 32px 24px;">
              <p style="margin:0; font-size:16px; line-height:26px; color:#475467;"><strong>{{workspace_name}}</strong> is set up. Invite your team and send your first notification.</p>
            </td>
          </tr>
          <tr>
            <td style="padding:0 32px 32px;">
              <table role="presentation" cellpadding="0" cellspacing="0" border="0">
                <tr>
                  <td align="center" bgcolor="{{default $tenant.primary_color "#4F46E5"}}" style="border-radius:8px;">
                    <a href="{{{action_url}}}" style="display:inline-block; padding:14px 28px; font-size:16px; line-height:20px; font-weight:bold; color:#ffffff; text-decoration:none; border-radius:8px;">Open {{workspace_name}}</a>
                  </td>
                </tr>
              </table>
            </td>
          </tr>
          <tr>
            <td style="padding:0 32px 32px; border-top:1px solid #eaecf0;">
              <p style="margin:16px 0 0; font-size:12px; line-height:18px; color:#98a2b3;">{{default $tenant.name "Acme"}} · {{default $tenant.properties.address "123 Market St"}}<br>
              You received this because you created a workspace. <a href="{{{$hosted_preference_url}}}" style="color:#98a2b3; text-decoration:underline;">Unsubscribe or manage preferences</a>.</p>
            </td>
          </tr>
        </table>
        <!--[if mso]></td></tr></table><![endif]-->
      </td>
    </tr>
  </table>
</body>
</html>
```

Use `{{ }}` (double braces) for values that go into HTML — it HTML-escapes and keeps injected markup safe — and `{{{ }}}` (triple) only for URLs (`action_url`, `$hosted_preference_url`) and the subject, preheader, and plain-text part, which are not HTML. See [Handlebars Helpers](handlebars-helpers.md).

### Checklist before you save

- [ ] Content table is `width:100%; max-width:600px` (not a fixed 600px)
- [ ] An MSO ghost table wraps it (Outlook stays fixed-600)
- [ ] All layout CSS is inline (the only `<style>` allowed is the optional dark-mode media query)
- [ ] Web-safe fonts; body ≥ 14px, headings 22–28px, line-height ~1.5
- [ ] One bulletproof CTA, ≥ 44px tall, action-verb label
- [ ] Every image has `alt` plus `max-width:100%; height:auto`, served from a public https URL
- [ ] Full `<html><head></head><body>` document with a hidden preheader
- [ ] Footer has a working `{{{$hosted_preference_url}}}` unsubscribe link

## Structure and deliverability

A responsive layout is not enough — these decide whether the email reads well and reaches the inbox.

- **Inverted pyramid.** One idea per email: branded header → one clear headline → 2–3 sentences of context → a single primary CTA → footer. Don't bury the CTA or stack competing asks.
- **Set a distinct, catchy preheader.** It is the inbox preview line after the subject — 40–140 characters that add a **new hook**, distinct from the subject *and* from the first visible line of the body. If it echoes either, the inbox preview reads as a duplicate: Gmail shows the preheader, then the first body text right after it. Left blank, clients pull the first body text (often a link or "view in browser"), so always set it. To stop the opening copy from bleeding into the preview after a short preheader, pad the hidden preheader with zero-width spacers — append several `&zwnj;&nbsp;` after your text. It needs a `<body>` tag to attach to (see [Body](#body)).
- **Keep the plain-text part useful.** HTML and plain text are both sent. Leave `text` empty to auto-generate it from the HTML, or write your own for OTP, receipt, and outreach emails, where plain text is what many recipients read. A real multipart email also scores better with spam filters.
- **Mind the image-to-text ratio.** Aim for ≤ ~40% images and ≥ 60% live text. Image-only emails land in spam and show nothing when images are blocked — prefer HTML/CSS for headers and always set `alt` text.
- **Unsubscribe and sender.** Every email needs a **visible** unsubscribe link (Gmail and Yahoo require easy opt-out) — put `{{{$hosted_preference_url}}}`, the per-recipient signed link to SuprSend's hosted preference page, in the footer, not hidden. Use `{{$embedded_preference_url}}` only when you host your own preference page. Keep a recognisable `from_name`. (Sending domain, SPF, DKIM, and DMARC are vendor setup, not the template.)

## From email to notification: common recipes

A template is only the content. These patterns pair the email with the SuprSend flow that sends it — read the `suprsend-workflow-schema` skill for the workflow JSON.

- **Transactional** (receipt, password reset, invite): one email, sent at once. Author the variant, then start it with `workflows_trigger`, or with `events_track` when an event drives the workflow (a single `send_email` node). Keep promotional content minimal (CAN-SPAM).
- **Welcome / onboarding series:** several emails over days. One workflow with `send_email` nodes separated by `delay` nodes (Day 0 welcome → Day 2 tips → Day 5 nudge), each pointing at its own template. `workflows_save_draft` → `workflows_publish`.
- **Promotional / announcement to many users:** one email to a whole audience. Put the recipients in a list (`lists_upsert`, static or dynamic by query), then send with `broadcasts_trigger`. A dynamic list targets a segment without managing membership by hand.
- **Product update / digest:** batch many items into one email. Use a `digest` node in the workflow, and in the HTML iterate the batched items with a Handlebars `{{#each}}` loop (Merge-Tag rows are the Design-Editor equivalent).

The design rules above still apply to every recipe. For a notification that spans channels, add a variant per channel (inbox, push, SMS, Slack) to the same template so the message stays consistent everywhere.

## Accessibility and contrast

Readable for everyone, and intact when images are blocked — this also helps deliverability.

- **Live text, not images, for words.** Keep the headline, body, and CTA as real HTML text. Outlook (and often Gmail) block images by default; if an image held your headline or CTA, the email then says nothing. Use images for photos and decoration only.
- **Contrast.** Meet WCAG AA — **4.5:1** for body text, and **3:1** for large text (≥ 24px) and the CTA label on its button. Dark text on light reads best; avoid grey-on-grey.
- **Real headings.** Use `<h1>`–`<h6>` for structure, not a bold `<p>`; screen readers navigate by headings.
- **Layout tables are decoration.** Put `role="presentation"` on every layout `<table>` so screen readers don't read rows and cells as data (the skeleton already does).
- **Language and alt text.** Set `lang` on `<html>`. Give informative images a descriptive `alt`, and decorative images `alt=""` so they are skipped.
- **Never rely on colour alone.** A coloured status word also needs text or an icon.

## Dark mode

Dark mode is a default for a large share of readers, and clients differ — some keep your colours, some partially invert, some fully invert. Design so the email survives all three.

- **Build a solid light-mode email first, then layer dark styles on top.**
- **Declare support and add a dark override** in `<head>` (honoured by Apple Mail and a few others; most clients auto-adjust instead). This `<style>` block is the one allowed exception to inline-only CSS — keep all *layout* CSS inline, and let Gmail strip this block and fall back gracefully:

```html
<meta name="color-scheme" content="light dark">
<meta name="supported-color-schemes" content="light dark">
<style>
  @media (prefers-color-scheme: dark) {
    .email-bg   { background:#121212 !important; }
    .email-card { background:#1e1e1e !important; }
    .email-text { color:#e6e6e6 !important; }
  }
</style>
```

Add the matching classes (`email-bg`, `email-card`, `email-text`) to the elements in the skeleton.

- **Recolour every coloured text element, not just the card.** The dark media query only recolours elements that carry a class it targets. An inline `color:` on a `<strong>`, a wordmark, a price, or a table cell with no class keeps its light-mode colour — so dark text on the now-dark card turns invisible. Give every coloured text element a dark-mode class (or a colour that works on both backgrounds).
- **Avoid pure `#000000` and `#FFFFFF`** — use a soft dark (~`#121212`) and an off-white so auto-inversion does not look harsh.
- **Logos:** use a transparent PNG; if the logo is dark, add light padding or a subtle stroke so it stays visible on a dark background (a pure-black logo disappears).
- **Test both modes** in Apple Mail and the Gmail app before publishing.

## Buttons and images

- **CTA copy.** Label the button with an action and its outcome — "Open workspace", "View your invoice" — never "Click here". One primary CTA per email (repeat it at the bottom only for a long email); keep it 200–300px wide and ≥ 44px tall.
- **Host images on SuprSend.** Upload with `assets_upload` and use the returned URL. Never use a `data:` URI (Gmail and Outlook block them) or a local path. Tenant branding (`{{$tenant.logo}}`) is already hosted.
- **Image specs.** Full-width ≤ 600px (a header is 600×200–300); supply a **2× retina** source (1200px for a 600px slot); set `style="display:block; max-width:100%; height:auto; border:0;"` so it scales on mobile; keep the whole email under ~100KB (Gmail clips ~102KB). Prefer HTML/CSS over images for simple headers.

### Generating a banner image

When a visual genuinely adds value — a promotional hero, a product or lifestyle shot — generate it with your own image capability and include it, but host it on SuprSend first; do not inline it as a `data:` URI (Gmail and Outlook block those).

1. Generate the image at 600px wide (1200px for a 2x retina banner), and keep it small.
2. Upload it with `assets_upload` — pass `base64` (or a `data:` URI) for an image up to 100 KB, or a public `url` for a larger file. It returns `{ url }`, the public link.
3. Reference that URL, with alt text and mobile scaling:

```html
<img src="THE-URL-FROM-assets_upload" alt="40% off everything this weekend" width="600" style="display:block; max-width:100%; height:auto; border:0;">
```

**Keep the headline and CTA as live text, never baked into the image.** Images are off by default in Outlook and often Gmail, so an image-only hero shows nothing until the reader turns images on, and image-only emails score worse with spam filters. Use a generated image to *enrich* a text email, not to carry it — and for a plain coloured header, HTML/CSS still beats an image.

## Verified behaviour (overrides the docs below)

- **Plain-text part:** if `text` is empty, it's generated from the rendered HTML **at send time** (not at commit).
- **`from_address` and `reply_to` are ignored** when the email is sent through SuprSend's built-in email vendor; they apply only with your own email vendor.
- **`extra_to`, `cc`, `bcc`, `reply_to`** are comma-separated address strings. If any one address in a list is malformed after rendering, that **entire list is silently dropped** at send time.
- **`preheader` / `email_markup`** need a `<body>` tag / a `</head>` tag in the HTML respectively, and are ignored for `plain_text` bodies (see [Body](#body)).
- **Updates merge with stored content:** omitted top-level keys keep their stored values, and `body` is merged key by key — `body.raw`, `body.designer` and `body.plain_text` are each merged field by field. Switching `body.type` keeps the other types' stored content. To clear a field, send it explicitly as `""`.

## Documentation

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.suprsend.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---


# Email

> Design email templates using the drag-and-drop editor, raw HTML, or plain text - with variables, tenant branding, display conditions, and email markup.

The email editor has three modes - **Design Editor** (drag-and-drop), **HTML Editor** (raw code), and **Plain Text** (text fallback). Plain Text is always sent alongside HTML - you don't choose between them, both go out.


Email HTML Editor with code and live preview

***

## HTML Editor

For full control, switch to the **HTML** tab. Write or paste HTML directly - the live preview renders on the right. Supports Handlebars variables inside the HTML (`{{order_id}}`, `{{{tracking_url}}}`).


HTML Editor

> **Warning:**
>
> Email clients strip many HTML/CSS features:
>
> * **Gmail** - strips `<style>` in head (partially), `position`, `float`, `<form>` elements
> * **Outlook** - uses Word rendering engine. No `<div>` layouts, `max-width`, `float`, `border-radius`. Use `<table>` for everything.
> * **Yahoo** - strips `<style>`, rewrites class names
> * **Apple Mail** - most permissive (supports `<style>`, media queries, web fonts)
> * **All clients** - no JavaScript, no `<form>`, no external fonts (except Apple Mail)
>
> Check support at [Can I Email](https://www.caniemail.com/) and [Campaign Monitor CSS](https://www.campaignmonitor.com/css/).

> **Tip:**
>
> **AI prompt - generate email HTML:** *"Generate a responsive HTML email template for \[describe use case]. Use these variables: \[list with sample values]. Use table-based layout, inline CSS, and web-safe fonts for Gmail, Outlook, and Apple Mail."*

> **Tip:**
>
> **AI prompt - validate HTML:** *"Check this email HTML for compatibility across Gmail, Outlook, Apple Mail, and Yahoo. Flag tags or CSS that will be stripped. Suggest inline-style alternatives. \[paste HTML]"*

***

## Design Editor

The drag-and-drop editor builds responsive emails by default - layouts adapt to mobile automatically. No media queries needed. (If you use the HTML Editor instead, responsive behaviour depends on your code.)

The bottom toolbar has **Undo / Redo**, a **Preview** button (eye icon) for a full rendered preview, and a **Desktop / Mobile** toggle to check how the email looks on each device.

The right sidebar has five panels: **Content** (drag blocks), **Blocks** (saved reusable rows), **Body** (global defaults), **Images** (free stock photos from Unsplash, Pexels, Pixabay), and **Uploads** (your own uploaded images - hosted by SuprSend, available across all templates).

### Body defaults (set these first)

Before adding content, configure the **Body** panel (right sidebar) - these are the global defaults that apply to every block unless overridden.


Body panel - General settings

**Content Width** - default is 600px. This is the standard for email. Increase only if you have a specific reason.

**Font Family** - not all fonts render in all email clients. Web-safe fonts that work everywhere: Arial, Helvetica, Georgia, Times New Roman, Verdana, Tahoma. Google Fonts and custom fonts may fall back to system defaults in Outlook and Gmail. If you need a specific custom font uploaded, reach out to support.

**Text Colour** / **Background Colour** - set your brand defaults here so you don't repeat them on every block.

**Link Colour** / **Underline** - global link styling.


Body panel - Links

### Content blocks

Drag blocks from the **Content** panel into a row. Click any block to see its settings.

**Heading** - for section titles. Renders as h1, h2, h3, or h4 depending on the font size you set. Use the rich toolbar for bold, italic, colour, and alignment.

**Paragraph** - body text. Rich toolbar for bold, italic, underline, links, lists, and merge tags. Supports Handlebars variables inline.

**Button** - CTA button. Set the URL (supports variables like `{{{action_url}}}`), background colour, text colour, border radius (for rounded corners). **Width** is auto by default - turn auto off and set a fixed pixel width for consistent sizing across clients. If you want tenant-branded buttons, use the **Tenant** block instead.

**Image** - three ways to add: upload directly, paste a public URL, or browse the **Images** panel (free stock photos). The Image URL field supports variables (e.g., `{{product_image_url}}`). Always set **Alt Text** - it can be static ("Product image") or dynamic (`{{product_name}}`). Alt text shows when images are blocked and helps accessibility.

**Divider** - horizontal line separator. Configure colour, thickness, width percentage, and padding.

**HTML** - raw HTML block for custom code. Supports Handlebars variables inside the HTML. Useful for custom tables, embedded widgets, or code from external tools.

**Table** - data table for order line items, pricing breakdowns, comparison grids. Cell contents support variables.

**Menu** - horizontal navigation links (header or footer). Configure labels, URLs, separator character, font, and alignment.

**Tenant** - pre-built branded header, footer, or button that auto-renders each tenant's logo, colours, and links. See [Tenant branding](#tenant-branding).

### Rows and columns

Emails are structured as **rows** containing **columns**. Drag the **Columns** block to add a row with your preferred layout (1-col, 2-col, 3-col, asymmetric).


Column layout presets

Each row has: background colour, background image, display condition, and device-specific overrides (Desktop/Mobile tabs). Use the row header icons to delete, duplicate, or save as a reusable block.

Each column has: its own background, padding, and border. Drag column edges to resize. Add or remove columns with the **+** and **delete** icons.

### Merge Tags (dynamic lists)

Merge Tags let you associate a row with an array variable - the row repeats for each item at send time. This is how you build order line items, product lists, or batched notification digests.

1. Declare an array in the Variables panel (Input Payload).
2. Click a row - an array association icon appears in the bottom-left.
3. Select your array. The row turns green.
4. Inside that row, use Merge Tags or `{{` to insert array item variables (e.g., `{{product_name}}`, `{{price}}`).

Merge Tags work on **rows and columns** - the entire row repeats for each array item. Don't associate both a row and a column inside it with the same array, or it won't work correctly.

> **Note:**
>
> Merge Tags only appear in the toolbar when variables are defined in the Variables panel.

### Display conditions

Show or hide any row or block based on runtime data - e.g., show a "Pro" badge only for premium users, or a tenant-specific banner.

1. Select the row or block.
2. Expand **Display Condition** in the settings panel.
3. Set **Property**, **Operator**, and **Value**. Combine with **+ AND** or **+ OR**.


Display Conditions

Operators: `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=`. `==` checks the value and doesn't match the datatype whereas `===` also matches datatype along with value.

### Saved blocks

Save any row as a reusable block - click the **save** icon in the row header, name it, and it appears in the **Blocks** panel for all templates. Saved blocks work at the **row level only** (not individual columns or blocks).

Saved blocks are a copy-on-insert - editing the saved block later doesn't update templates that already use it.

### Tenant branding

The **Tenant** block auto-renders a branded header, footer, or button using the tenant's profile (logo, colours, address). Select a tenant in the Variables panel to preview.

For custom control beyond the Tenant block, use `$tenant` variables directly:

* `{{$tenant.logo}}`, `{{$tenant.primary_color}}`, `{{$tenant.secondary_color}}`
* `{{$tenant.name}}`, `{{$tenant.properties.address}}`
* `{{$hosted_preference_url}}` - unsubscribe link

***

## Adding dynamic content

Variables in email use [Handlebars](https://docs.suprsend.com/docs/handlebars-helpers.md) syntax - `{{variable_name}}` for regular values, `{{{variable}}}` for URLs with special characters.

**In the Design Editor** - use the **Merge Tags** button in the text toolbar to insert variables from a dropdown. Or type `{{` in any text field for auto-suggestions. Variables work in text blocks, button URLs, image URLs, alt text, and HTML blocks.

**In the HTML Editor** - write Handlebars directly in the HTML source. Variables render in the live preview.

Set up your variable data in the **Variables panel** (`{}` tab in the left sidebar) before using them. See [The Variables panel](https://docs.suprsend.com/docs/templates.md#the-variables-panel) for details on Input Payload, Recipient, Tenant, and Actor.

> **Warning:**
>
> If a variable cannot be rendered at send time (missing or mismatched data), SuprSend discards the email for that user. Other channels in the same template group are still sent.

***

## Plain Text

Plain text is always sent alongside HTML - you don't choose between them. It's the fallback for recipients who block HTML, and improves deliverability (spam filters score multi-part emails higher).


Plain Text editor

**Auto mode** - leave blank and SuprSend auto-generates plain text from the rendered HTML at send time.

**Custom mode** - write your own. Click **Fetch from HTML** to pull the current HTML as a starting point, then edit. Once you edit, auto-generation stops.

Best for: sales outreach, OTP/verification codes, internal alerts - anywhere design doesn't matter and deliverability does.

***

## Email Markup (JSON-LD)

Email Markup adds rich interactive features directly in the Gmail inbox - no need to open the email. Add JSON-LD to the **Email Markup JSON** field in Email Settings. Supports Handlebars variables. It's inserted just before `</head>`, so the HTML must contain a `</head>` tag (otherwise the markup is dropped).

**Common use cases:**

* **Order tracking** - delivery status card with tracking link
* **Event RSVP** - one-click Yes/No/Maybe buttons in the inbox
* **Flight boarding pass** - flight details, departure, arrival
* **Review request** - star rating directly in the inbox
* **Invoice/receipt** - order summary with line items and total

```json theme={"system"}
{
  "@context": "http://schema.org",
  "@type": "Order",
  "merchant": { "@type": "Organization", "name": "{{$tenant.name}}" },
  "orderNumber": "{{order_id}}",
  "potentialAction": {
    "@type": "TrackAction",
    "target": "{{{tracking_url}}}"
  }
}
```

> **Warning:**
>
> **Testing markup:** set the From and To addresses to the **same Gmail account** (e.g., send from and to `you@gmail.com`) with any body content. Gmail allows markup testing when sender = recipient without registration. For production use, you must [register with Google](https://developers.google.com/gmail/markup/registering-with-google).

> **Tip:**
>
> **AI prompt - generate email markup:** *"Generate schema.org JSON-LD email markup for \[describe use case]. Use these Handlebars variables: \[list]. Return valid JSON-LD for the Email Markup field. Use triple braces for URLs."*

***

## Email settings

Before previewing or committing, configure subject, sender, and preheader. Click the **pencil icon** above the editor to open Email Settings.


Email Settings panel

**Subject** - keep under 50 characters (mobile clients truncate). Supports variables like `{{order_id}}`.

**From Name** / **From Email** - display name and sender address. Left blank = picked from your [vendor settings](https://docs.suprsend.com/docs/vendors.md). Domain must be verified. From Email and Reply To are ignored when sending through SuprSend's built-in email vendor.

**Preheader** - preview text next to the subject in the inbox. Inserted right after the HTML `<body>` tag — dropped if the HTML has no `<body>` tag, and not used for plain-text-only emails. If blank, email clients pull the first body text (often unhelpful). Set this explicitly. 40–140 characters.

**CC / BCC / Reply To / Add Multiple Tos** - all optional, all support variables. Separate multiple addresses with commas; if any address in a list is malformed, that whole list is silently dropped at send time.

**Headers** - optional. Set `In-Reply-To` and `References` so Gmail and Outlook show related emails as one conversation. For example, the "quote requested", "quote updated" and "quote expiring" emails for the same quote land in one thread instead of three. These are the only two headers you can add, each at most once.


Headers in Email Settings

| Header | What it holds |
| - | - |
| `In-Reply-To` | One message ID in angle brackets: the email this one follows |
| `References` | One or more message IDs in angle brackets, separated by spaces, oldest first |

Gmail and Outlook thread emails only when both headers and the subject match, so set both headers to the same message ID, like `<quote-{{quote_id}}@mail.routewise.example>`. Each template is sent on its own and doesn't know the IDs of earlier emails, so one ID built from data they share is the simplest way to tie them together.

Values support variables like the subject. Each value can be up to 900 characters on one line, and can't be blank. Use the same value in every template you want in the same thread.

Give every template in the thread the same subject too, like `Quote {{quote_id}} for {{lane}}`, and put what changed (requested, updated, expiring) in the body. Neither client threads emails with different subjects, even when the headers match.

Headers are part of the variant, so each [variant](https://docs.suprsend.com/docs/templates.md) can set its own. In a template's JSON content (Management API, CLI or MCP), they go in `headers`:

```json norun theme={"system"}
"headers": [
  { "name": "In-Reply-To", "value": "<quote-{{quote_id}}@mail.routewise.example>" },
  { "name": "References", "value": "<quote-{{quote_id}}@mail.routewise.example>" }
]
```

> **Tip:**
>
> **AI prompt - optimize subject + preheader:** *"I'm sending a \[transactional/marketing] email for \[describe notification]. Current subject: \[subject]. Current preheader: \[preheader]. Suggest 3 pairs that work together (subject under 50 chars, preheader 40-90 chars). Preserve Handlebars variables."*

***

## Preview and test

Use the **eye icon** in the bottom toolbar for a full preview. Toggle **Desktop** / **Mobile** to check responsive behaviour.

Click **Test** (top-right) to send a real email. See [Testing](https://docs.suprsend.com/docs/templates.md#test) for the full guide.

## Commit

Click **Commit** to publish. The commit snapshots: editor content, Plain Text, and all Email Settings.

* Design Editor, HTML Editor, and Plain Text all save independently. **Whatever editor is open at the time you commit - that version gets committed and published.** Always verify you're on the right tab before committing.
* If Plain Text is blank, it's auto-generated from the rendered HTML at send time.

***

## Frequently asked questions

### Which fonts work reliably across email clients?

Web-safe fonts that render everywhere: Arial, Helvetica, Georgia, Times New Roman, Verdana, Tahoma, Courier New. Google Fonts and custom fonts may fall back to system defaults in Outlook and many webmail clients. Apple Mail is the most permissive. If you need a specific custom font, contact support to get it uploaded.

### Design Editor or HTML - which gets committed?

Whichever tab is **active when you click Commit**. They save independently. Always verify you're on the right tab before committing.

### What happens if Plain Text is blank?

SuprSend auto-generates it from the rendered HTML at send time. Click **Fetch from HTML** to preview what it looks like. Once you edit the plain text manually, auto-generation stops.

### How do Merge Tags work with arrays?

Associate a row with an array variable - the row repeats for each item. Inside the row, variables refer to array item properties (e.g., `{{product_name}}`). This works on rows and columns. Don't associate both a row and a column inside it with the same array.

### Can I use variables in image URLs and alt text?

Yes. The Image URL field supports variables like `{{product_image_url}}`. Alt text also supports variables - use `{{product_name}}` for dynamic alt text or a static string for fixed descriptions.

### Why does my email look different in Gmail vs Outlook?

Each email client has different CSS support. Gmail strips `<style>` blocks; Outlook uses Word's rendering engine (no border-radius, max-width, div layouts). Use inline styles, table-based layouts, and web-safe fonts. Check [Can I Email](https://www.caniemail.com/) for specifics.

### Can I use Handlebars inside the HTML block?

Yes. The HTML content block in the Design Editor supports Handlebars variables - write them directly in the HTML source.

### How do I make related emails show up in one thread in Gmail or Outlook?

In each template's Email Settings, set the `In-Reply-To` and `References` [headers](#email-settings) to the same message ID, built from an ID the emails share, and give the templates the same subject. For example, `<quote-{{quote_id}}@mail.routewise.example>` and the subject `Quote {{quote_id}} for {{lane}}` in the "quote requested", "quote updated" and "quote expiring" templates group every email about one quote into one conversation. Both headers and the subject need to match.

### How do Saved Blocks work?

Save any row as a reusable block from the row header. Saved blocks are available in the **Blocks** panel across all templates. They're a copy-on-insert - editing the original doesn't update existing templates. Saved blocks work at the row level only, not individual columns or content blocks.

---
name: email-report-template
description: Use when sending any status report or run summary by email — ticket updates, follow-up sweeps, queue digests. Defines the one HTML template, its five status colour variants, light and dark rendering, and the client constraints that make an email render correctly in Outlook.
---

# Status report emails

One template, five colour variants. Never invent a layout, and never send a
report as plain prose or as a markdown table pasted into a mail body.

Reports are read by one person, repeatedly, often on a phone, usually to answer
a single question: **does this need me?** Everything below serves that.

## Hard rules

These are not style preferences. Breaking one produces an email that renders
wrong in a real mail client.

1. **Light base, dark as an override — never a dark-themed email.** Build the
   email light and add a `@media (prefers-color-scheme: dark)` block that
   overrides it. A design that is already dark gets treated a second time by
   the client and arrives muddy with unreadable body text. Declare both meta
   tags: `<meta name="color-scheme" content="light dark">` and
   `<meta name="supported-color-schemes" content="light dark">`.
   **Inline styles beat `<style>` rules**, so every dark override needs a class
   on the element and `!important`, or it silently does nothing. Apple Mail,
   iOS Mail and Outlook for Mac/iOS honour this. Gmail and Outlook for Windows
   do not — they apply their own inversion to the light version, which is
   exactly why the base must be light.
2. **Tables for layout.** Outlook on Windows renders with the Word engine: no
   flexbox, no grid, no float, no positioning. Every structural element is a
   `<table cellpadding="0" cellspacing="0" border="0" role="presentation">`.
3. **Inline styles on every element.** Many clients strip `<style>` blocks
   entirely. A `<style>` block carries only the mobile query and the dark
   overrides; the email must still look correct with it removed.
4. **Full width.** `width="100%"` on every structural table, no fixed pixel
   width and no `max-width`, so the mail fills whatever the reading pane gives
   it. Side padding is 32px, 18px below 620px, and that is the only gutter.
5. **Explicit column widths on the data table.** Without them one column
   swallows the row. Use 16 / 22 / 28 / 34 and set `white-space:nowrap` on the
   status header.
6. **No webfonts, no background images, no SVG, no emoji, no icon fonts.**
   System font stack only.
7. **Break long tokens.** Identifiers, GUIDs and error codes get
   `word-break: break-all;` or they force a horizontal scrollbar on a phone.
8. **Minimum 14px body text, 20px title.** Anything smaller fails on a phone.
9. Rounded corners and shadows are optional decoration. Outlook squares them
   off. Never let one carry meaning.

## Layout

Top to bottom, always this order. Omit a section rather than pad it.

- **Status band** — the variant colour, white text. Title, then one meta line:
  date, which run this was, who the ticket concerns and their role.
- **Lede callout** — tinted panel, 3px left border in the variant colour. Two
  to four sentences on what happened and what is now true. No preamble.
- **Ticket table** — one row per ticket. Columns: Ticket, What went out,
  Status · resolution, Notes.
- **Explanation sections** — zero to three. Heading in the variant colour with
  a hairline rule beneath, then prose. Only where the "why" is not obvious.
- **Action block** — only when something genuinely needs the reader. Heading
  "One thing needing you" (or "N things needing you"), always amber, never the
  variant colour, in every variant. Omit the block entirely when nothing is
  needed; never write "nothing needed here".
- **Footer** — muted, one line, hairline rule above.

## Colour variants — light

One variant per email, chosen from the dominant outcome of the run. The band
and the section headings share a value; the pill is the tinted pair. Class
names are `band-<key>`, `lede-<key>`, `pill-<key>`, `sec-<key>`.

| Variant | key | When | Band / headings | Pill bg | Pill text |
|---|---|---|---|---|---|
| Resolved | `resolved` | closed, resolved, reporter confirmed | `#1f7a4d` | `#e4f2ea` | `#14603a` |
| In progress | `inprogress` | actioned, approved, work started | `#1f5fa8` | `#e4edf8` | `#194e8a` |
| Waiting | `waiting` | waiting on reporter, chased, stalled | `#9a6208` | `#fbf0dc` | `#7a4e06` |
| Blocked | `blocked` | needs you, failed, escalated | `#a32b2b` | `#f8e7e7` | `#8a2424` |
| Digest | `digest` | queue summary, multi-ticket sweep | `#44505e` | `#eceff2` | `#39434f` |

Light neutrals, identical in every variant:

| Role | Class | Value |
|---|---|---|
| Page background | `.page` | `#f4f5f7` |
| Card background | `.card` | `#ffffff` |
| Body text | `.t-body` | `#1f2328` |
| Muted text | `.t-muted` | `#5c6670` |
| Hairline | `.th` `.td` `.foot` | `#e3e6ea` |
| Table header background | `.thead` | `#f7f8fa` |
| Action heading / rule | `.act-h` | `#9a6208` / `#c8891a` |
| Link | `.link` | `#1f5fa8`, underlined |

## Colour variants — dark

Applied only inside `@media (prefers-color-scheme: dark)`, every value with
`!important`. The band keeps its hue and loses lightness; the pill inverts to a
dark tint with a light face; the section heading lightens so it still reads as
the accent against a dark card.

| Variant | Band | Pill bg | Pill text | Section heading |
|---|---|---|---|---|
| Resolved | `#1b6b44` | `#1c3b2c` | `#7fd3a6` | `#5cc08c` |
| In progress | `#1b528f` | `#1b3350` | `#8fbdf0` | `#7ab3ef` |
| Waiting | `#85540a` | `#3b2f14` | `#e2b765` | `#dfae5a` |
| Blocked | `#8d2626` | `#3d2020` | `#f0a0a0` | `#ef9a9a` |
| Digest | `#39434f` | `#2a3138` | `#b6c0ca` | `#a8b3bf` |

Dark neutrals: page `#15181c`, card `#1c2024`, body text `#e6e9ec`, muted
`#9aa4ae`, hairline `#2e343a`, table header `#22272c`, action heading `#dfae5a`
with rule `#8a6a1c`, link `#7ab3ef`.

## Type

- Sans: `-apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`
- Mono, for identifiers, codes and field names:
  `ui-monospace, SFMono-Regular, Consolas, "Liberation Mono", monospace`
- Title 20px/1.3 bold · meta 13px · lede 15px/1.55 · table 14px/1.45 ·
  section heading 16px bold · body 15px/1.6 · footer 12px
- Sentence case throughout. No ALL CAPS labels, no exclamation marks, no
  trailing period on a heading.

## Skeleton

Emit this, substituting the bracketed parts. `{KEY}`, `{BAND}`, `{PILL_BG}`,
`{PILL_TEXT}` come from the light table; `{D_BAND}`, `{D_PILL_BG}`,
`{D_PILL_TEXT}`, `{D_HEAD}` from the dark one. Emit the variant rules for the
one variant in use, not all five.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<meta name="supported-color-schemes" content="light dark">
<title>[subject line]</title>
<style>
  @media only screen and (max-width:620px){
    .pad{padding-left:18px!important;padding-right:18px!important}
    .col-notes{display:none!important}
  }
  @media (prefers-color-scheme: dark){
    .page{background:#15181c!important}
    .card{background:#1c2024!important}
    .t-body{color:#e6e9ec!important}
    .t-muted{color:#9aa4ae!important}
    .thead{background:#22272c!important}
    .th,.td{border-color:#2e343a!important}
    .foot{border-top-color:#2e343a!important}
    .act-h{color:#dfae5a!important;border-bottom-color:#8a6a1c!important}
    .band-{KEY}{background:{D_BAND}!important}
    .lede-{KEY}{background:{D_PILL_BG}!important;border-left-color:{D_BAND}!important}
    .pill-{KEY}{background:{D_PILL_BG}!important;color:{D_PILL_TEXT}!important}
    .sec-{KEY}{color:{D_HEAD}!important;border-bottom-color:#2e343a!important}
  }
</style>
</head>
<body class="page" style="margin:0;padding:0;background:#f4f5f7;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" class="page" style="background:#f4f5f7;">
<tr><td align="center" style="padding:0;">

<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" class="card" style="width:100%;background:#ffffff;">

  <tr><td class="pad band-{KEY}" style="background:{BAND};padding:22px 32px;">
    <div style="margin:0;font:700 20px/1.3 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#ffffff;">[ticket key] [what changed]</div>
    <div style="margin:6px 0 0;font:400 13px/1.45 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#ffffff;opacity:.88;">[date] &middot; [which run] &middot; [reporter, role / department]</div>
  </td></tr>

  <tr><td class="pad" style="padding:24px 32px 0;">
    <table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
      <tr><td class="lede-{KEY} t-body" style="background:{PILL_BG};border-left:3px solid {BAND};padding:14px 18px;font:400 15px/1.55 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#1f2328;">
        [2-4 sentences: what happened, what is true now]
      </td></tr>
    </table>
  </td></tr>

  <tr><td class="pad" style="padding:22px 32px 0;">
    <table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="border-collapse:collapse;font:400 14px/1.45 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;">
      <tr class="thead" style="background:#f7f8fa;">
        <th width="16%" align="left" class="th t-body" style="padding:10px 12px;border:1px solid #e3e6ea;font-weight:700;color:#1f2328;">Ticket</th>
        <th width="22%" align="left" class="th t-body" style="padding:10px 12px;border:1px solid #e3e6ea;font-weight:700;color:#1f2328;">What went out</th>
        <th width="28%" align="left" class="th t-body" style="padding:10px 12px;border:1px solid #e3e6ea;font-weight:700;color:#1f2328;white-space:nowrap;">Status &middot; resolution</th>
        <th width="34%" align="left" class="th t-body col-notes" style="padding:10px 12px;border:1px solid #e3e6ea;font-weight:700;color:#1f2328;">Notes</th>
      </tr>
      <tr>
        <td valign="top" class="td t-body" style="padding:12px;border:1px solid #e3e6ea;color:#1f2328;">
          <strong style="font-family:ui-monospace,SFMono-Regular,Consolas,monospace;">[ticket key]</strong><br>
          <span class="t-muted" style="color:#5c6670;">[one-line subject]</span>
        </td>
        <td valign="top" class="td t-body" style="padding:12px;border:1px solid #e3e6ea;color:#1f2328;">
          <strong>[action taken]</strong><br>
          <span class="t-muted" style="color:#5c6670;">[comment id &middot; round n of N &middot; what it asks]</span>
        </td>
        <td valign="top" class="td" style="padding:12px;border:1px solid #e3e6ea;">
          <span class="pill-{KEY}" style="display:inline-block;background:{PILL_BG};color:{PILL_TEXT};padding:3px 10px;font-size:13px;font-weight:600;">[Status]</span><br>
          <span class="t-muted" style="color:#5c6670;">[transition, priority, due date]</span>
        </td>
        <td valign="top" class="td t-body col-notes" style="padding:12px;border:1px solid #e3e6ea;color:#1f2328;">[what the reporter was told]</td>
      </tr>
    </table>
  </td></tr>

  <tr><td class="pad" style="padding:26px 32px 0;">
    <div class="sec-{KEY}" style="font:700 16px/1.4 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:{BAND};padding-bottom:8px;border-bottom:1px solid #e3e6ea;">[heading]</div>
    <p class="t-body" style="margin:12px 0 0;font:400 15px/1.6 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#1f2328;word-break:break-word;">[prose]</p>
  </td></tr>

  <!-- omit this block entirely when nothing is needed -->
  <tr><td class="pad" style="padding:26px 32px 0;">
    <div class="act-h" style="font:700 16px/1.4 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#9a6208;padding-bottom:8px;border-bottom:1px solid #c8891a;">One thing needing you</div>
    <p class="t-body" style="margin:12px 0 0;font:400 15px/1.6 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#1f2328;word-break:break-word;">[exactly what to do, and where]</p>
  </td></tr>

  <tr><td class="pad" style="padding:24px 32px 28px;">
    <div class="foot t-muted" style="border-top:1px solid #e3e6ea;padding-top:14px;font:400 12px/1.5 -apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;color:#5c6670;">
      Drafted by [agent] &middot; [run name] &middot; anything off, reply to this mail
    </div>
  </td></tr>

</table>

</td></tr>
</table>
</body>
</html>
```

## Content rules

- **Subject:** `[ticket key] [what changed]`, or for a sweep
  `Queue sweep — N tickets, M need you`. No date, no `Report:` prefix.
- The lede says what is **now true**, not a step-by-step of what you did.
- One table row per ticket. A sweep of nine tickets is nine rows, not nine
  sections.
- Explanation sections answer "why", and only where the why is not obvious.
  Two short sections beat one long one. Never more than three.
- The action block lists only what is **the reader's to do** and that you
  genuinely cannot do yourself. A console-only step qualifies; "monitor this"
  does not.
- Mono-format every identifier, group name, error code and field name.
- Never put a token, password, secret or decoded credential in an email, in any
  form, including as an example.
- State uncertainty where it exists — "no tool available to me reads this" is
  useful and correct. Never imply a check that was not run.

## Before sending, verify

- [ ] Light base; dark only inside the `prefers-color-scheme` block
- [ ] Both meta tags say `light dark`, and every dark override has a class and
      `!important`
- [ ] Every structural element is a table at `width="100%"`, no fixed px width
- [ ] Data table columns carry explicit widths; status header is `nowrap`
- [ ] Inline styles everywhere; removing the `<style>` block changes nothing
      but mobile and dark
- [ ] One variant colour used, and amber only on the action block
- [ ] No long unbroken identifier without `word-break`
- [ ] Action block present only when something is genuinely needed
- [ ] No credential anywhere in the body

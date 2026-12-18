# Gerber Life College Plan Promotional Email

A promotional email for the Gerber Life Insurance College Plan. It's hand-coded in **HTML and CSS** with responsive tables, live text and **bulletproof VML buttons** for Outlook, and it was tested across email clients with **Litmus**.

**[View the live preview →](https://gerber-ln-cp-en-4998.netlify.app/)**

<img src="screenshots/email-full.png" alt="Full view of the Gerber Life College Plan email" width="420">

---

## Overview

The email introduces a plan that combines life insurance with saving for a child's future. A bold hero with a "Get quote" call to action leads into a two-by-two grid of benefits: rates to fit your budget, life insurance protection, a guaranteed benefit and flexible use. A second call to action, a phone number and a brand trust banner ("Since 1967") follow.

## Tech stack

| Tool | Used for |
| --- | --- |
| **HTML** | Nested, table-based layout that renders the same in Outlook, Gmail, Apple Mail and Yahoo |
| **CSS** | Inline styles plus embedded media queries for mobile |
| **VML** | Rounded "Get quote" buttons that Outlook for Windows can draw |
| **ESP merge tags** | `${clickthrough('…')}` tracked links and `${KITCODE}`, ready for the sending platform |
| **Litmus** | Rendering checks across clients and devices |

## How it's built

### Bulletproof buttons
Each call to action is a live-text HTML button for modern clients. Outlook for Windows gets a matching `v:roundrect` inside an MSO conditional comment:

```html
<!--[if mso]>
<v:roundrect href="${clickthrough('#')}" style="width:180px;height:40px;v-text-anchor:middle;" arcsize="100%" …>
<![endif]-->
```

The button stays clickable and on brand even when images are turned off.

### Responsive tables
- A fixed 640px container becomes full width on phones.
- Utility classes such as `.wrap`, `.hide`, `.show` and `.center` let columns stack and swap content below 480px.
- The benefit tiles collapse from two columns to one.

### Live text
The headline, body copy, benefit titles and buttons are real text. Copy can be edited without re-exporting images, and the email stays readable with images blocked.

### Client fixes
- A `u + .em_body` selector targets Gmail's mobile web app.
- A Yahoo-only media query hides content Yahoo can't display.
- A hidden preheader controls the preview text shown next to the subject line.

## Accessibility

- `lang="en"` on the document
- Layout tables marked `role="presentation"`, so screen readers skip the table structure
- One `h1` for the main headline
- Meaningful `alt` text on icons and logos, and an empty `alt` on purely decorative images
- Phone numbers set as `tel:` links, so mobile readers can tap to call

## Project structure

```
gerber-ln-cp-en-4498/
├── index.html   # The complete email
└── images/      # Logo, benefit icons, trust badge and social icons
```

## What this project shows

- Responsive promotional email built with tables
- Outlook support through MSO conditional comments and VML
- Live text and accessible email markup
- Code that's ready for a sending platform (ESP merge tags and tracked links)

---

*Gerber Life names, logos and imagery belong to their owner. This repository is shared as a portfolio sample.*

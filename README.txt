FOUR CLASSICS: RECAST & RETOLD — EMAIL TEMPLATES

Use edm-auto.html for the combined email. It follows the reader’s light/dark
preference in supporting email clients. The original edm-dark.html and
edm-light.html remain available as fixed-mode reference versions.
Keep the assets folder beside the HTML files for local previews.

The templates follow PDF/EDM Dark.pdf and PDF/EDM Light.pdf:
600px email width, black/gold colours, original hero and sponsor artwork,
editable body text, exhibition details and three programme cards.
The magenta video thumbnail and programme placeholders are intentional:
they appear in the supplied designs.

BEFORE SENDING
1. Upload the files in assets/ to your email platform or public HTTPS host.
   Replace each relative src="assets/..." with the corresponding hosted URL.
   Local image paths will not load in recipients' email clients.
2. Replace every URL containing https://example.com/REPLACE_:
   REPLACE_VIDEO_URL, REPLACE_EXHIBITION_URL and REPLACE_PROGRAMMES_URL.
3. Replace the two magenta programme images when final artwork is available.
4. Add your email platform's unsubscribe/preferences and sender address footer.
   No platform-specific merge tags were assumed.
5. Import the HTML as a custom HTML email and send test messages to your
   target clients (including Outlook, Gmail and Apple Mail) before distribution.

IMPLEMENTATION
Table-based layout, inline core styles, HTML background colours, Outlook
600px wrapper and 96dpi settings, responsive column stacking and image alt text.
Hero and sponsor credits are raster artwork extracted at 2x from the PDFs.
Body and programme text remain editable HTML. Headings use Impact with
Arial Narrow/Arial fallbacks; exact typography depends on installed fonts.
Custom fonts are not embedded because email-client support is inconsistent.
The supplied PDF programme dates and wording have been preserved.
Email clients can override colours in automatic dark mode.

VALIDATION
HTML structure, local image references, image signatures and file sizes checked.
No live email-client rendering or inbox delivery testing has been performed.

AUTOMATIC LIGHT / DARK MODE
The combined edm-auto.html uses light-mode inline styles as the fallback.
It declares support for both colour schemes, then applies the dark palette
with @media (prefers-color-scheme: dark). Outlook data-ogsc/data-ogsb hooks
provide additional targeting where those attributes are present.
The hero uses one shared image (assets/hero-light.png) in both modes.
The footer artwork switches to the corresponding PDF version.
Hidden dark footer artwork is excluded from classic Outlook using conditional markup.

The mode follows the preference exposed by the email client. Email HTML
cannot reliably detect or enforce the reader’s mode in every client. Some
clients ignore these rules or automatically recolour emails, so exact dark
mode matching is not guaranteed universally.
Support reference: https://www.caniemail.com/features/css-at-media-prefers-color-scheme/

To preview in a browser, switch the OS appearance and refresh, or emulate
prefers-color-scheme: light / dark in browser developer tools.
Upload all assets referenced by edm-auto.html, including the shared hero and both
footer variants. Test real messages in the email clients used by your audience.
Combined-template validation: balanced markup, existing image references,
palette role coverage and both footer image-swap variants checked. Inbox rendering
has not been tested.

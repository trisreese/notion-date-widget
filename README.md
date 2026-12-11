# Today date widget

A small, responsive black and white date card. It greets Tristan based on the visitor's local time and displays today's date with an ordinal day (for example, “december 11th”).

## Add it to Notion

Notion embeds a webpage by URL, so first publish `index.html` to any static host that gives you a public HTTPS URL (for example, GitHub Pages, Netlify, or Vercel). Then in Notion:

1. Type `/embed` and choose **Embed**.
2. Paste the published page URL.
3. Resize the embed to about 440 px wide by 285 px tall.

No build step is needed. Poppins loads from Google Fonts, with a system sans-serif fallback. The card adapts to narrower embed widths.

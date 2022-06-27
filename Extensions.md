Futago implements several extensions and features over the Gemini and Gemtext markup specifications, here's a list of them.

## Syntax highlighting

Preformatted text blocks allows for a line of "alt text", much like Markdown. If that alt text is recognized by highlight.js as a valid language identifier, it will syntax highlight the block accordingly.

## ANSI escape codes

If the alt text is `ansi`, ANSI color codes are parsed within the block.

## Emoji favicons

If a `/favicon.txt` URL is found at the current host, an attempt is made to parse the emoji contained within with Twemoji and set the image as favicon.

[RFC: gemini://mozz.us/files/rfc_gemini_favicon.gmi](gemini://mozz.us/files/rfc_gemini_favicon.gmi)
# Portfolio: notes for coding it

## The files
| File | What it is |
|---|---|
| Main.dc.html | The home page |
| Landing.dc.html | Top section, with the hidden corrupted version |
| WorkSpotlight.dc.html | Selected work |
| LeadCards.dc.html | Leadership ID cards |
| AllWork.dc.html | All work stamp collection |
| paper-page.png | The paper image in Research |

These are **reference, not a ready website**. They use the design tool's own template syntax (`{{ }}`, `<sc-if>`, `<dc-import>`, `DCLogic`), so they will not run in a normal browser. The layout, inline styles, SVG drawings, `<style>` blocks and the logic inside each class carry over well to plain HTML/JS or React.

## Order of the home page
Landing, Selected work, Research, Leadership, About me, Where I've been, Skills, Achievements, Postcard, footer.

## Style
- Fonts (Google Fonts): Space Grotesk for headings, Inter for text, STIX Two Text for the paper
- Ink `#111318`, white `#FFFFFF`, grey text `#474D59`
- Accents: blue `#2B47E5`, lime `#C6FF4D`, coral `#FF5A36`, yellow `#FFD84D`

## Interactions to rebuild
- Landing: click your name 3 times for the corrupted version
- Research: switch between paper and dataset, Cite it, Copy citation
- About: three panels that open
- Skills: periodic table, hover or tap
- Achievements: medals, game cases and the spinning disc
- Postcard: opens the visitor's mail app (`mailto:`)
- All work: stamps and filters

## Before it goes live
- **Paper image:** use `paper-page.png` in place of the `/_blob/...` address, which only works in the design. Keep the CC BY 4.0 credit line under it.
- **Photos:** the grey picture boxes (`data-picture-slot`) still need your photos and screenshots.
- **Impact factor:** the page says 4.9. Some other sites list a different figure, so check it on the publisher's page.
- **Skills:** TypeScript, JavaScript, C++, Java and Arduino came from your GitHub. Keep only what you can talk about.
- **Email:** it is visible to anyone who visits, so expect some spam.
- **Phones:** test on a real phone. Anything that works on hover must also work on tap.

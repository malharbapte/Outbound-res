# Outbound RVs — homepage redesign

A design prototype for the Outbound RVs homepage. Single self-contained HTML file,
no build step and no dependencies beyond Poppins from Google Fonts.

**Live:** https://malharbapte.github.io/Outbound-res/

## Structure

    index.html            the page
    images/               hero, showroom, handover photos
    video/van-dust.mp4    full-bleed film in the dealership section
    mobile-test.html      standalone harness for testing colour and contrast on a phone

## What is real and what is not

- Photography is real: hero, showroom and handover images are Outbound's own.
- Stock listings are the current live stock, with real prices.
- Solara weights are real. The remaining Tare, ATM and payload figures are sample
  values pending correct specifications.
- Reviews are Wonderland RV's published testimonials, standing in until Outbound's
  own are supplied.
- Headings are set in Aviano Sans (loaded locally from `fonts/`). Body copy is Poppins throughout.

## Notes

The design follows the Outbound brand guidelines developed alongside this prototype:
warm monochrome neutrals, olive in two steps, square corners, no containers, and a
22 degree slanted block as the signature device. Accents are used sparingly — blue
for technical information, rose for the human moments, orange for clearance only.

Dark mode follows the device setting and is deliberately loosely coupled: one block
at the end of the stylesheet re-points the semantic tokens, and deleting it removes
the feature with no side effects.

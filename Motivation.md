
There is no right and wrong when it comes to typographic expression. This is simply a guide to help us design and implement consistent vertical typographic rhythm.

#### High margin of error

Many design systems only provide a series of independent token collections, for family, size, weight, style, line-height, letter-spacing that can be applied interchangeably. Most of these combinations don't produce useful results, or even worse don't exist at all.

For example, if we don't load a particular webfont, when a browser can't find the true bold or italic version of a font, will often create faux bold and italics by stretching and slanting the glyphs which renders the information uninteligible and makes typophiles very sad.

#### Unpredictable rhythm

Traditionally, in typography, space between lines of text is measured from the baseline. On the web, browsers behave differently. The bounding box of the text, or the distance from the ascender to the descender, is vertically centered to it's line-height.

<img src="https://github.com/a7sc11u/tailwind-compositor/raw/master/plugin/images/vertical-metrics.png" width="400"/>

[Vertical Metrics](https://vertical-metrics.netlify.app)

As a result, when rendering text, unline any other dom element, the browser adds space above and below each line of text. So our layout implementation may require optical adjustments, depending on the order of UI components, font, font-size and line-height.

#### Solution

Compositor only enables font styles configured in the system, and the baseline grid works as a guide to achieve a better typographic hierarchy and rhythm. The margin of error is minimized and the "correct" solution is easier to identify.


# HTML
create svg letters for "HELLO". Eg.:

`<g id="H-letter">`
  `<line class="H-left-stroke" x1="17" y1="0" x2="17" y2="124" stroke="#000" fill="none" stroke-width="34" />`
  `<line class="H-mid-stroke" x1="33" y1="62" x2="68" y2="62" stroke="#000" fill="none" stroke-width="34" />`
  `<line class="H-right-stroke" x1="84" y1="0" x2="84" y2="124" stroke="#000" fill="none" stroke-width="34" />`
`</g>`
represents H letter with svg lines.

# CSS (SCSS)
create animations for each letters separately.
 - `H-left-stroke` class, used for H letter left line.
 - `H-mid-stroke`  class, used for H letter middle line.
 - `H-right-stroke`  class, used for H letter right line.
 - `stroke-dasharray` - attribute is a presentation attribute defining the pattern of dashes and gaps used to paint the outline of the shape;
 - `stroke-dashoffset` - attribute is a presentation attribute defining an offset on the rendering of the associated dash array.

## CSS Properties

**Transition**
- Timing Function:
  - ease
  - linear
  - ease-in
  - ease-out
  - initial
  - inherit
  - ease-in-out
  - cubic-bezier

**Flex Box** `display:flex`
- Only affects direct child elements.
- flex-direction: column/row/column-reverse/row-reverse
- flex-wrap: wrap/nowrap/wrap-reverse - Should it wrap the elements?
- flex-flow: shorthand for direction and wrap
- justify-content: 
  - center
  - flex-start - default
  - flex-end
  - space-around - spaces them with equal spacing.
  - space-between - no spacing on ends.
- align-items: Vertical alignment
  - center
  - flex-start
  - flex-end
  - stretch - stretches to fill container vertically.
  - baseline

[FlexBox Resource](https://www.w3schools.com/css/css3_flexbox.asp)

**Max-Width** 

- Scale img, video, object, embed

**Text-Transform**
- lowercase: makes all of the letters in the selected text lowercase.
- uppercase: makes all of the letters in the selected text uppercase.
- capitalize: capitalizes the first letter of each word in the selected text.
- none: leaves the text's case and capitalization exactly as it was entered.
- inherit: gives the text the case and capitalization of its parent.
- full-width: Is a keyword forcing the writing of a character inside a square, allowing them to be aligned in the usual East Asian scripts.

**Display**
- Block - Span width of their container. Linebreak after element.
- Inline - Span width of their content.
- Inline-block - Display like inline but allows you to manipulate full box model.

**Position**
- Static
- Relative - relative to default position.
- Fixed - fixed to viewport.
- Absolute - positioned relative to the nearest positioned ancestor.
- Sticky - relative until value reached, then fixed.

**Overflow**
- Visible - No clipping.
- Hidden - Clipped content is invisible.
- Scroll - Scrollbars always displayed. Even for no clipped content.
- Auto - Scrollbars only for clipped content.
- Overflow-x/Overflow-y - Just modify x and y overflow values.

**Float**
- left - The element floats to the left of its container
- right- The element floats to the right of its container
- none - The element does not float (will be displayed just where it occurs in the text). This is default
- inherit - The element inherits the float value of its parent

**Clear**
- none - Allows floating elements on both sides. This is default
- left - No floating elements allowed on the left side
- right- No floating elements allowed on the right side
- both - No floating elements allowed on either the left or the right side
- inherit - The element inherits the clear value of its parent

_Clearfix:_
```
.clearfix:after {
  content: "";
  display: table;
  clear: both;
}
```

**Text-indent** Move Text.

**Background-Position** Shift background image.

**Pseudo Classes**
- :last-child
- :hover
- :focus
- :active
- :visited
- :first-child
- :last-child
- :nth-child(even)/:nth-child(an+b)
- :nth-of-type()

[Resource](https://css-tricks.com/pseudo-class-selectors/?utmr=http%3A%2F%2Fcampus.codeschool.com%2Fcourses%2Fcss-cross-country%2Flevel%2F8%2Fsection%2F1%2Fpseudo-sitzmark)

**Pseudo Element**
- :after - `content: 'Content to add after';`
- :before
- :first-letter
- :first-line

[Resources](https://css-tricks.com/pseudo-element-roundup/?utmr=http%3A%2F%2Fcampus.codeschool.com%2Fcourses%2Fcss-cross-country%2Flevel%2F8%2Fsection%2F1%2Fpseudo-sitzmark)

## CSS Tips
- **Vendor Prefixes**
  - webkit -Safari/chrome
  - moz - Firefox
  - ms - I.E.
  - o - Opera

[Can I Use](https://caniuse.com/)

- **Center Element**

_Block Element:_ Define a width. Add `margin:0 auto;`

_Inline Element:_ `text-align:center`

- **Base65 Encode Images** 

https://www.davidbcalhoun.com/2011/when-to-base64-encode-images-and-when-not-to/

## Responsive/Adaptive Design
- Use ems instead of pixels. `target/context=result`

[FlexMath](http://responsv.com/flexible-math/)

- Fluid Design: Use percentages

**Media Queries**
```
@media screen and (max-width:320px) {
    body {
        font-size:100%
    }
}
```

- max-wdith
- min-width 
- orientation
- aspect-ratio
- color
- color-index
- resolution
- scan
- grid
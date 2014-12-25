The Shoes DSL is wonderful, but it does have some quirks. In Shoes 4, we are making changes to the DSL where necessary for clarity and consistency, and even to add features!

Here's a summary of the changes to the Shoes DSL in Shoes 4

<table>
  <tr>
    <th>Feature</th>
    <th>Shoes 3</th>
    <th>Shoes 4</th></tr>
  <tr>
    <td>out-of-bounds rgb colors</td>
    <td>Wraps values, so that 256 is equivalent to 1, and -1 is equivalent to 255. Likewise, 1.1 is equivalent to 0.1, and -0.1 is equivalent to 0.9.</td>
    <td>Uses the closest valid value, so that 256 is equivalent to 255, and -1 is equivalent to 0. Likewise, 1.1 is equivalent to 1.0, and -0.1 is equivalent to 0.0.</td>
  </tr>
  <tr>
    <td>Clickevents on Elements with blocks</td>
    <td>Elements like oval did not take a block</td>
    <td>Elements like oval do take a block and when those elements are clicked, the block is executed.</td>
  </tr>
  <tr>
    <td>semantics of left/top/width etc. for background changed</td>
    <td>The behavior was not exactly like described in the manual/as exhibited in CSS.</td>
    <td>The behavior is modeled after the role model of CSS and like the manual describes it.</td>
  </tr>
  <tr>
    <td>Emphasis</td>
    <td>Allows the option of choosing between "normal", "oblique", or "italic" type of emphasis.</td>
    <td>Takes true/false to set text to be normally italicized or not</td>
  </tr>
  <tr>
    <td>Weight</td>
    <td>Allows the option of choosing between "ultralight", "light", "normal", "semibold", "bold", "ultrabold", or "heavy" for type of boldness applied</td>
    <td>Takes true/false to set text to be normally bolded or not</td>
  </tr>
  <tr>
    <td>Underline</td>
    <td>Allows providing the options for the style of the underline with the following choices: "none", "single", "double", "low", and "error".</td>
    <td>Allows providing the options for the style of the underline with the following choices: "none", "single", "double", and "error".</td>
  </tr>
  <tr>
    <td>Button text</td>
    <td>Buttons have no <code>#text</code> method</td>
    <td>Buttons have <code>#text</code> method that returns the text displayed on the button</td>
  </tr>
  <tr>
    <td>width/height and margins</td>
    <td>If an element is asked for its width, it responds with the space it occupies MINUS the margins, e.g. the width of the element alone.</td>
    <td>If an element is asked for its width, it responds with the space it occupies (own width + margins). If you want to know the space the element alone takes up use element_width/element_height.</td>
  </tr>
  <tr>
    <td>Arc and start left/top (see [#423](https://github.com/shoes/shoes4/issues/423))</td>
    <td>left and top treated as center of element</td>
    <td>left and top treated as left/top of bounding box around element.</td>
  </tr>  
</table>
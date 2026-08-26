# Margin and Padding practice

For this first exercise, simply edit the `style.css` file so that the divs look like the image below. Only edit the CSS where instructed in the file.  You should only have to change the values of the margin and padding for this exercise. You should not have to add or remove properties in the CSS, or touch the HTML.

![outcome](./desired-outcome.png)

### Self-check 
Use this section to check your work. On _these_ projects, your goal isn't to attain 100% pixel perfection, but to use the tools you've learned to get relatively close to the desired output.

- Div One and Div Three have 32px between their text and border.
- Div One has 12px between it and any other element on the page.
- There is a 48px gap between Div Two and Div Three.
- Div Three is aligned to the right.
- Div Three's alignment is achieved using `margin` (and not float, flexbox, etc.).

## Completion Notes

Completed by adjusting only `padding` and `margin` values, no other properties touched.

- `.one`: `padding: 32px` for the text-to-border spacing, `margin: 12px` for spacing to neighboring elements.
- `.two`: `margin-bottom: 48px` to create the gap above `.three`.
- `.three`: `padding: 32px` to match `.one`'s spacing, `margin-left: auto` for right alignment.
- Initially wanted to right-align `.three` without hardcoding a pixel-based margin, since that'd only look right at one specific container width. Looked up how to do this and landed on `margin-left: auto`, which pushes the element as far right as the available space allows — it only works because `.three` has a fixed `width` set; without that, the div has no defined size for `auto` to push against.
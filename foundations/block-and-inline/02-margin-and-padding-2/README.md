# Margin and Padding #2

This one is a little nicer looking, and a little closer to something you might see in the real world. You'll need to change a little more than just margin and padding to make it look exactly right.

## Desired outcome
![desired outcome](./desired-outcome.png)

### Self Check
Use this section to check your work. On _these_ projects, your goal isn't to attain 100% pixel perfection, but to use the tools you've learned to get relatively close to the desired output.

- Just as a reference, the font size in the desired outcome image is 16px. Aim to replicate the image *within reason*.

## Completion Notes

Completed primarily through margin and padding adjustments across the card, title, content, and button sections.

- Traced which class belonged to which section first, before touching any values, to avoid guessing blind.
- Noticed `.content` had no margin value at all initially — spacing looked inconsistent with the other sections until `margin-bottom: 10px` was added to match.
- Button stayed inline next to the content instead of dropping to its own line and centering. Root cause: buttons aren't block-level by default, so `margin: auto` had nothing to act on. Fixed by adding `display: block` alongside the existing margin rule, which is what actually let auto-centering take effect.
# Descendant Combinator
Understanding how combinators work can become a lot easier when you start playing around with them and see what exactly is affected by them versus what isn't.

The goal of this exercise is to apply styles to elements that are descendants of another element, while leaving elements that *aren't* descendants of that element unstyled.

You can use either type or class selectors for this exercise; use whichever you may feel you want to practice with more. The HTML file is set up (so no need to edit anything in it) such that any combination of selectors will work, so if you're feeling adventurous you can even try combining a type *and* class selector for the descendant combinator.

The properties you need to add are:

* Only the `p` elements that are descendants of the `div` element should have a yellow background, red text, a font size of 20px, and center aligned.

## Desired Outcome
![desired outcome](./desired-outcome.png)


### Self Check
- Do the elements that contain the text "This should be styled" have the correct styles applied?
- Do the elements that contain the text "This should be unstyled" have no styles applied?

## Completion Notes

Completed using a descendant combinator with a class selector: `div .text`, targeting elements with the `text` class that are nested anywhere inside a `div`, regardless of nesting depth.

- Chose a class selector over the more literal `div p` type selector since the exercise allows either — worth remembering both are valid here, since `div p` maps more directly to how the requirement is worded ("p elements that are descendants of div").
- Key concept: the space between selectors means *descendant*, not *direct child* — applies no matter how deeply nested the element is inside the div, not just one level down.
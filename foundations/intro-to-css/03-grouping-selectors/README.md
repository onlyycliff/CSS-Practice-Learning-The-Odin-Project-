# Grouping Selectors

Let's build a little off the previous exercise. Here, you're going to give two elements each a unique class name, then add rules for styles that both elements share as well as their own unique styles. Make sure you take a good look at the outcome image below to see exactly what is unique about each element, and what both elements have in common.

This will help you further practice adding classes and using class selectors, so be sure you add the class attribute in the HTML file. For the remainder of these exercises, the format of any colors is entirely up to you; we trust you'll practice using the different values! The properties you need to add to each element are:

- **The first element**: a black background and white text
- **The second element**: a yellow background
- **Both elements**: a font size of 28px and a list of fonts containing `Helvetica` and `Times New Roman`, with `sans-serif` as a fallback

## Desired Outcome

![desired outcome](./desired-outcome.png)

### Self Check

- Does each element have a unique class name?
- Did you use the grouping selector for styles that both elements share?
- Did you make separate rules for the styles unique to each element?

## Completion Notes

Completed in full — two unique classes, shared styles via a grouping selector, unique styles in separate rules.

- First instinct was to give both elements a second, shared class name (e.g. `class="btn parent"`) and style that shared class directly. That's a legitimate real-world pattern, but it's not what this exercise is checking, so switched to the comma-separated grouping selector syntax (`.parent, .student { }`) instead.
- Initially wrote the shared styles using the universal selector (`*`) rather than the grouping selector — worked visually since the page has nothing else on it, but caught that it wasn't actually the syntax the exercise asked for and corrected it to properly target just the two classes.
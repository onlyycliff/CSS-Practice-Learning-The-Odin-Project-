# CSS Methods

This next exercise for CSS Foundations is going to give you a closer look at the cascade, in particular specificity and rule order. Both the HTML and CSS files are filled out for you, so instead of adding rules yourself, you will simply be editing what is provided.

There are a few elements that have some sort of specificity or rule order issue in the provided CSS file. It's up to you to figure out what issue is affecting an element, and how to fix it. You can edit the CSS file by adding, removing, or editing selectors for a declaration block, or by moving declaration blocks around. **You should not edit the HTML file or any of the actual styles in the CSS**.

There are multiple ways to solve this exercise, so we have provided some of the possible solutions for each element.

Issues with the cascade can be the bane of their existence for many when it comes to CSS. While you won't become a cascade expert from this exercise alone, and there are other ways to deal with these issues, it is still super helpful to see how these issues affect our final styles and why it's important to order rules carefully.

## Desired Outcome

![desired outcome](./desired-outcome.png)

### Self Check

- Did you make sure to not edit the HTML file?
- If you added selectors to the CSS, do they target a valid HTML element?

## Completion Notes

Fixed two cascade issues without touching the HTML or any property values — only selectors and rule structure.

- **`small-para`**: as a plain class selector, it tied with the later `.para` block at equal specificity (0,1,0), so `.para`'s `font-size: 22px` was winning by source order and silently overriding the intended 14px. Changed the selector to `p.small-para`, bumping specificity to (0,1,1) so it wins on specificity itself rather than depending on which block happens to come later in the file.
- **`confirm-button`**: removed an unnecessary div-ancestor grouping and switched the selector from a class to the element's existing `id`, using ID-level specificity to guarantee the green background and bold white text beat the conflicting `.button` rule regardless of order.
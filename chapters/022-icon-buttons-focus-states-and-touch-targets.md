# Chapter 22: Icon Buttons, Focus States, and Touch Targets

## Make the control usable, not just the symbol visible

A 16px icon may be easy to see but difficult to tap. Put it inside a button or link with a comfortable hit area. Provide a visible keyboard focus style and preserve the browser’s focus behavior unless you replace it with an equally clear style.

    .icon-button {
      min-width: 2.75rem;
      min-height: 2.75rem;
      display: inline-grid;
      place-items: center;
    }

    .icon-button:focus-visible {
      outline: 3px solid currentColor;
      outline-offset: 2px;
    }

The example uses CSS dimensions; choose sizes consistent with your product’s accessibility standards. Do not shrink the whole button to the SVG size.

## Separate icon and interaction

The SVG is visual content. The button owns click handling, disabled state, keyboard behavior, and accessible name. Use a real button for an action, and a real link for navigation.

## Exercises and answers

1. Should a clickable SVG replace a button?
   Answer: No. Use a semantic button or link.

2. What does focus-visible styling help?
   Answer: Keyboard users identify the currently focused control.

## Challenge and answer

Challenge: Design a 20px close icon with a larger click area.

Answer: Render the 20px icon inside a button with a larger minimum width and height, an accessible name such as Close dialog, a visible focus ring, and an appropriately disabled state if needed.

## Key takeaway

The interactive target and focus state belong to the button or link, not just the icon.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C WAI accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React docs](https://react.dev/learn)

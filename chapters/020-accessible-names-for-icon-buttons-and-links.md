# Chapter 20: Accessible Names for Icon Buttons and Links

## Label the control, not just the picture

A button containing only an icon needs a programmatic name that explains its action. Use visible text whenever it fits. If the design requires an icon-only control, add an aria-label to the button or link.

    <button type="button" aria-label="Close dialog">
      <FiX aria-hidden="true" />
    </button>

For a link, describe its destination or action. “Link” or “icon” is not a useful name. If the same button changes between play and pause, update its accessible name with its state.

Do not rely solely on a tooltip: it may not appear for keyboard, touch, or screen-reader users.

## Examples

Good: aria-label="Open shopping cart".
Weak: aria-label="Cart icon".
Better with visible text when space allows: a cart icon followed by “Cart”.

## Exercises and answers

1. Where should aria-label usually go for an icon button?
   Answer: On the button element itself.

2. Which name is clearer: “gear” or “Open settings”?
   Answer: “Open settings”, because it describes the action.

## Challenge and answer

Challenge: Label a button that removes a row from a list.

Answer:

    <button type="button" aria-label="Remove apples from list">
      <FiX aria-hidden="true" />
    </button>

Include the item name when several identical remove buttons appear.

## Key takeaway

Give the interactive element an action-focused name that makes sense out of context.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C WAI accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React docs](https://react.dev/learn)

# Chapter 28: Hover, Focus, and Interaction Feedback

## Style the control state

Hover and focus belong to the parent button or link, while the SVG can inherit color. Provide clear keyboard focus; do not make hover the only feedback because touch users do not hover.

    .icon-link {
      color: #334155;
    }

    .icon-link:hover {
      color: #175cd3;
    }

    .icon-link:focus-visible {
      outline: 3px solid #175cd3;
      outline-offset: 3px;
    }

Keep the visual state aligned with the semantic state. A disabled button should use the disabled attribute and appropriate interaction behavior; lowering opacity alone does not disable it.

## Example

A trash icon button can gain a warning color on hover, but its accessible name should already say “Delete item”. Confirm before destructive actions where the product requires it. Ensure focus is visible even if the pointer is not present.

## Exercises and answers

1. Why is hover not enough?
   Answer: Keyboard and touch users may not receive hover feedback.

2. Which element should usually own focus styles?
   Answer: The interactive button or link.

## Challenge and answer

Challenge: Add keyboard and pointer feedback to a settings icon link.

Answer: Give the anchor a meaningful accessible name, style hover and focus-visible separately, retain a visible outline, and keep the SVG decorative if visible text already names the link.

## Key takeaway

Make interaction feedback available to pointer, keyboard, and touch users.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)

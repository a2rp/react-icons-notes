# Chapter 25: Theme Icons with CSS Variables

## Let icons follow the theme

Use CSS variables for shared colors and sizes. If an icon uses currentColor, it follows the computed text color of its parent.

    :root {
      --icon-size: 1.25rem;
      --icon-muted: #596273;
      --icon-accent: #175cd3;
    }

    .toolbar-icon {
      width: var(--icon-size);
      height: var(--icon-size);
      color: var(--icon-muted);
    }

Set a modifier class for a special state instead of hard-coding the same color on every icon. This makes a later theme change easier.

## Example

A “favorite” control can use the normal text color, then switch to an accent color when selected. Keep the selected state understandable with an accessible label or visible text, not color alone.

## Exercises and answers

1. What does currentColor inherit?
   Answer: The element’s computed text color.

2. Why use a design token instead of repeating a hex color?
   Answer: One token can update the whole design consistently.

## Challenge and answer

Challenge: Add default, muted, and danger icon styles.

Answer: Define color tokens in one theme scope; create semantic classes such as icon--muted and icon--danger; apply them to intended SVGs; pair destructive or error states with clear text.

## Key takeaway

Theme with semantic CSS variables so icons remain consistent when the design changes.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

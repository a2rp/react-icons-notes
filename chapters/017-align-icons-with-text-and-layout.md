# Chapter 17: Align Icons with Text and Layout

## Inline and flex alignment

An inline SVG may sit on the text baseline differently from a font glyph. You can tune its vertical alignment or place the icon and text in a flex container. Avoid positioning every icon with arbitrary pixel offsets; start from a shared layout rule.

    .icon-label {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
    }

    .icon-label svg {
      width: 1em;
      height: 1em;
      flex: none;
    }

Use a consistent gap token. For a multi-line label, decide whether the icon aligns with the first line or is centered with the full block. Test longer translations and larger text settings.

## Example

A “Download report” link uses a download icon and label. The icon stays fixed-size with flex: none, while the text may wrap on a narrow screen. The accessible name comes from the visible text; the icon can be decorative.

## Exercises and answers

1. What does flex: none help prevent?
   Answer: The icon shrinking unexpectedly when the text container is narrow.

2. Why test longer labels?
   Answer: Wrapping can expose alignment issues hidden by short text.

## Challenge and answer

Challenge: Align a 20px icon with a two-line label.

Answer: Use inline-flex with align-items: flex-start or a deliberate center alignment based on design, keep the icon fixed-size, and add a consistent gap. Review it with zoom and narrow widths.

## Key takeaway

Use layout rules and test real text lengths instead of nudging each SVG by eye.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

# Chapter 19: Decorative Icons and Hidden Semantics

## Hide decoration, preserve meaning

An icon is decorative when nearby text already communicates the same thing. Marking the SVG aria-hidden prevents screen readers from announcing an extra object or confusing icon name.

    <button type="button">
      <FiTrash aria-hidden="true" />
      Delete
    </button>

The visible word labels the button. The icon adds a visual cue. Do not hide an icon if it is the only thing that communicates a status or control purpose.

## Avoid redundant announcements

If a link says “Open settings” and contains a gear icon, announcing both “gear” and “Open settings” is usually unnecessary. Use the icon as decoration. If an icon is informative, pair it with a text alternative or visible explanation.

Do not use aria-hidden on a parent that contains focusable controls; it can hide interactive content from assistive technology.

## Exercises and answers

1. Should a search icon next to the word Search usually be announced separately?
   Answer: No, it can be decorative.

2. Is a warning icon with no nearby message always decorative?
   Answer: No. It may be the only visible sign of a meaningful warning.

## Challenge and answer

Challenge: A link contains an external-link icon and text “Official site”. How should the icon behave?

Answer: Hide the icon from the accessibility tree because the visible text names the link. If the new-window behavior matters, communicate that behavior clearly in text or accessible instructions.

## Key takeaway

Hide only redundant decoration; never hide the only source of important information.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

# Chapter 3: What Icons and SVGs Are

## An icon is a small visual sign

An icon communicates a short idea: search, close, save, or warning. SVG means Scalable Vector Graphics. SVG describes shapes with markup rather than a fixed grid of pixels, so it can stay crisp at many sizes.

A simplified SVG:

    <svg viewBox="0 0 24 24">
      <circle cx="10" cy="10" r="6" />
      <path d="M14 14l6 6" />
    </svg>

The circle and line could form a search symbol. Real icons often contain paths, fills, strokes, and accessibility attributes.

React Icons packages these SVG drawings as React components. You render them in JSX, pass supported props, and style the resulting SVG using CSS or component props. The icon itself does not decide whether the surrounding action is accessible; your interface must provide that meaning.

## Examples: symbol versus decoration

A search symbol beside the visible text “Search” is usually decorative because the text already explains the action. A standalone magnifying-glass button needs an accessible name such as “Search”.

Avoid using an icon as the only way to communicate a complex status. Pair it with text, such as a red warning icon plus “Payment failed”.

## Exercises and answers

1. Why does SVG scale well?
   Answer: It describes vector shapes rather than a fixed set of pixels.

2. What is missing from a standalone icon button?
   Answer: A programmatic accessible name and visible focus behavior.

## Challenge and answer

Challenge: Sketch an icon plus text for a “Saved” state.

Answer: Render a check icon next to the visible word “Saved”. Mark the icon decorative so assistive technology does not announce the same meaning twice.

## Key takeaway

SVG provides scalable drawings; the surrounding React interface supplies behavior, meaning, and accessibility.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

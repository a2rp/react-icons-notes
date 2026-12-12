# Chapter 18: Accessibility Foundations for Icons

## Meaning must reach every user

An icon’s shape may be obvious to its designer but unclear to someone else. Some people use screen readers, keyboard navigation, magnification, high contrast, or translated interfaces. Decide whether the icon is decorative or meaningful, then provide the right text alternative.

For interactive controls, the button or link needs an accessible name. A decorative SVG beside visible text can be hidden from assistive technology so it does not repeat the label. A meaningful standalone image may use an appropriate title or accessible label based on its context.

    <button type="button" aria-label="Close dialog">
      <FiX aria-hidden="true" />
    </button>

Also preserve visible keyboard focus, sufficient contrast, and a large enough touch target. Accessibility is a whole-control property, not just an SVG attribute.

## Exercises and answers

1. What should an icon-only button have?
   Answer: A clear accessible name and visible keyboard focus.

2. Should a decorative icon be announced when visible text already says the same thing?
   Answer: Usually no; hide it from the accessibility tree.

## Challenge and answer

Challenge: Review a gray information icon on a gray background with no text.

Answer: The icon has weak contrast and unclear meaning. Add explanatory text or an accessible name, choose sufficient contrast, and check that keyboard and zoom users can still understand its purpose.

## Key takeaway

Choose decorative or meaningful behavior deliberately, and audit the entire control.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C WAI accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React docs](https://react.dev/learn)

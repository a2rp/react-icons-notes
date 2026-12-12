# Chapter 12: Understand Icon Props and Defaults

## Props customize the SVG

React Icons components accept common SVG attributes and library options such as size and color. The exact API is defined by the installed package version. Common props include className, title, style, aria attributes, and event-related SVG props where appropriate.

    <FiBell size={24} color="rebeccapurple" />
    <FiBell className="notification-icon" aria-hidden="true" />

A numeric size commonly represents pixels in the component API, while CSS can size the icon with em, rem, or responsive rules. Check the official documentation when you need precise behavior.

Avoid passing unknown props or string values where the type expects a number. A title can provide an accessible name in some contexts, but for controls it is usually clearer to label the button or link itself.

## Examples

Use className for reusable styles; use size for a quick one-off; use aria-hidden for a decorative SVG when nearby text already explains it. Do not combine several competing size sources without understanding which CSS rule wins.

## Exercises and answers

1. Which prop helps attach a CSS class?
   Answer: className.

2. Should a title on the icon replace an accessible label on an icon-only button?
   Answer: Prefer an explicit accessible name on the button; the control needs a clear name.

## Challenge and answer

Challenge: Render a 20-pixel decorative bell in muted gray.

Answer:

    <FiBell size={20} color="#666" aria-hidden="true" />

For a design system, prefer a CSS class or token instead of repeating a raw color.

## Key takeaway

Props are convenient, but inspect the current API and prefer consistent design-system styles.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

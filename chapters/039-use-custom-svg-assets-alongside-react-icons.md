# Chapter 39: Use Custom SVG Assets Alongside React Icons

## Use the simplest asset form

React Icons is useful for catalog icons, while a custom SVG asset may be better for a product logo or illustration unique to your app. Many React build tools support SVG assets as URLs or React components, but the import behavior depends on the framework and configured loader. Follow the project’s documentation.

For a decorative logo asset:

    <img src="/brand-mark.svg" alt="" />

For a meaningful image, provide appropriate alternative text. If using an SVG component, ensure its title/ARIA behavior is correct. Avoid embedding untrusted SVG markup with unsafe HTML injection.

## Keep assets maintainable

Store custom assets in a clear folder, optimize them with trusted tooling, and preserve source/license information. Do not duplicate a standard icon already available in the chosen pack unless you need a deliberate custom variant.

## Exercises and answers

1. Why can SVG import syntax vary between Vite and another framework?
   Answer: Their build configuration and SVG loaders differ.

2. What is a safe default for an icon-only decorative image beside text?
   Answer: Use an empty alt or hide it from assistive technology as appropriate.

## Challenge and answer

Challenge: Your project uses an SVG as a logo link to the home page. How should you label it?

Answer: Give the link an accessible name such as “Acme home”. If the image itself supplies the name, provide meaningful alternative text; avoid duplicating the same announcement.

## Key takeaway

Use custom SVGs when they fit, but follow the framework’s loader and accessibility rules.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [SVG specification overview](https://developer.mozilla.org/docs/Web/SVG); [React DOM common props](https://react.dev/reference/react-dom/components/common)

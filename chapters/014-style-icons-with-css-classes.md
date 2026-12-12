# Chapter 14: Style Icons with CSS Classes

## Use className for reusable styles

React Icons components render SVG elements, so you can attach a className and style them with CSS. A class is useful when the same icon role appears in several places.

    import { FiSearch } from "react-icons/fi";

    <FiSearch className="search-icon" aria-hidden="true" />

    .search-icon {
      width: 1.25rem;
      height: 1.25rem;
      color: currentColor;
      flex: none;
    }

Scope styles so they do not accidentally change every SVG in the application. A broad rule such as svg { color: red } can affect charts, logos, and other graphics.

## Parent and child styling

Often the button owns color and hover behavior, while the SVG inherits it. If you style the icon directly, check CSS specificity and the generated SVG attributes. Browser devtools show the winning rule.

## Exercises and answers

1. Why avoid a global svg selector?
   Answer: It can unintentionally style unrelated SVG graphics.

2. What CSS value makes an icon use its parent’s computed text color?
   Answer: currentColor.

## Challenge and answer

Challenge: Style only icons inside a toolbar and keep them from shrinking.

Answer:

    .toolbar .toolbar-icon {
      width: 1.25rem;
      height: 1.25rem;
      flex: none;
      color: currentColor;
    }

Add toolbar-icon as className only to the intended components.

## Key takeaway

Attach deliberate classes and scope them to the component that owns the visual rule.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

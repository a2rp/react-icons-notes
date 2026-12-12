# Chapter 41: Combine React Icons with Component Libraries

## Compose instead of fighting the library

A component library may provide buttons, links, toolbars, and accessible state management. React Icons can supply the visual SVG inside those controls. Let the component library own interaction, focus, disabled state, and layout; let the icon provide the visual cue.

    import { IconButton } from "your-ui-library";
    import { FiEdit } from "react-icons/fi";

    <IconButton aria-label="Edit profile">
      <FiEdit aria-hidden="true" />
    </IconButton>

The import is illustrative. Exact component props differ by library and version. Follow both libraries’ documentation, especially for accessible names and size props.

## Avoid conflicting styles

A UI library may set SVG dimensions or color through slots, selectors, or theme tokens. Inspect the rendered styles before adding global CSS. Prefer the library’s supported icon slot or styling prop.

## Exercises and answers

1. Which component should own keyboard interaction?
   Answer: The semantic button or link from the component library.

2. What does the icon add?
   Answer: A visual symbol; it does not replace the control’s accessible name.

## Challenge and answer

Challenge: Add a delete symbol to a UI-library button and preserve accessibility.

Answer: Use the library’s button component, give it a specific accessible name such as “Delete report”, render the imported icon as decorative, and verify focus and disabled behavior using that library’s current docs.

## Key takeaway

Compose icons inside semantic controls and avoid duplicate style systems.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)

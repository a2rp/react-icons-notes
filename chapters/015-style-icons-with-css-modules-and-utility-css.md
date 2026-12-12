# Chapter 15: Style Icons with CSS Modules and Utility CSS

## Keep styling local to the component

CSS Modules create locally scoped class names. Import the module and pass the class to className:

    import styles from "./SearchButton.module.css";
    import { FiSearch } from "react-icons/fi";

    <button className={styles.button}>
      <FiSearch className={styles.icon} aria-hidden="true" />
      Search
    </button>

With utility CSS frameworks, pass size, color, and alignment classes to the SVG or parent as appropriate. Confirm your build scans the files where class strings appear; dynamic class construction can be missed by some utility-class scanners.

## Example utility classes

    <FiSearch className="h-5 w-5 shrink-0 text-current" aria-hidden="true" />

These class names are examples for a common utility-CSS style, not a requirement to use a specific framework. Keep control padding and target size on the button, not only on the icon.

## Exercises and answers

1. Why might a utility class not appear in the final CSS?
   Answer: The build may not detect a dynamically constructed class string or may not scan that source file.

2. Where should hit-area padding go?
   Answer: On the interactive control, such as the button or link.

## Challenge and answer

Challenge: Create a module-styled icon button with a visible label.

Answer: Add a button class for layout/padding, an icon class for fixed dimensions, and render the text label in the same button. Use a CSS Module class rather than a global selector.

## Key takeaway

Use the styling system your app already has and keep the control’s hit area on the control itself.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

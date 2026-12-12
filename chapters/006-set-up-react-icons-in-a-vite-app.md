# Chapter 6: Set Up React Icons in a Vite App

## Add an icon to an existing Vite project

A Vite React app uses normal React imports. Install the dependency from the app root:

    npm install react-icons

Then import an icon in a component file:

    import { MdFavorite } from "react-icons/md";

    function FavoriteButton() {
      return <button type="button"><MdFavorite /> Save</button>;
    }

Use the current Vite project setup guide if you are creating a new app; starter commands can change. In an existing app, you usually only need the package installation and a normal component import.

## Common Vite fixes

If Vite cannot resolve the import, check that the terminal is in the folder with the correct package.json. Verify the import path and export name. Restart the dev server after adding a dependency. If the app compiles but the icon is invisible, inspect browser devtools for SVG dimensions and CSS rules such as display, color, or opacity.

## Example: include styling

    .save-button svg {
      width: 1em;
      height: 1em;
      vertical-align: -0.125em;
    }

An em-based size follows the text size, which can help align an icon with a label.

## Exercises and answers

1. Does Vite need a special icon plugin?
   Answer: No. React Icons is imported as a package in React code.

2. What should you check first after a module-resolution error?
   Answer: Correct project folder, installed dependency, and valid import path/name.

## Challenge and answer

Challenge: Add a heart icon to a button and make it inherit the button text color.

Answer: Import a heart component from a documented pack, render it inside the button, and avoid a hard-coded fill color; use currentColor or inherited color styling as supported by the icon.

## Key takeaway

Vite uses ordinary package imports; diagnose installation, path, and CSS separately.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

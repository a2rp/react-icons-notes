# Chapter 11: Render Your First Icon

## Place the component in JSX

Once imported, an icon is rendered like any other React component:

    import { FaBeer } from "react-icons/fa";

    export function Greeting() {
      return <p>Welcome <FaBeer /></p>;
    }

The icon appears inline with surrounding text. You can put it inside a button, link, heading, or a layout container. Give the parent element the behavior, not the SVG itself.

## Try changes

Render a house icon next to “Home”, then render it alone in a button. Notice the difference: the label explains the first icon, while the standalone button needs an accessible name. The icon inherits the surrounding text color unless you style it differently.

If it does not show, look at the browser console and build output. Check the import, component capitalization, dependency installation, and CSS visibility. Do not use the text “FaBeer” in place of the component; that only displays characters.

## Exercises and answers

1. What syntax renders an imported component named HomeIcon?
   Answer: <HomeIcon /> inside JSX.

2. What does <HomeIcon>Home</HomeIcon> do?
   Answer: It passes children; icons generally do not use children as their drawing. Follow the component API rather than adding arbitrary children.

## Challenge and answer

Challenge: Create a “Settings” link with an icon and visible label.

Answer:

    import { FiSettings } from "react-icons/fi";

    <a href="/settings"><FiSettings aria-hidden="true" /> Settings</a>

The label provides the accessible name; the icon is decorative.

## Key takeaway

Render the imported component in JSX and provide meaning through the surrounding interface.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

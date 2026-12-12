# Chapter 43: Build an Accessible Navigation Bar

## Goal

Build a small navigation menu with icons, visible labels, and a clear current page. Icons help scanning, while link text provides meaning.

    import { FiHome, FiBookOpen, FiSettings } from "react-icons/fi";

    const links = [
      { href: "/", label: "Home", Icon: FiHome },
      { href: "/courses", label: "Courses", Icon: FiBookOpen },
      { href: "/settings", label: "Settings", Icon: FiSettings }
    ];

    function Navigation({ currentPath }) {
      return (
        <nav aria-label="Main navigation">
          {links.map(({ href, label, Icon }) => (
            <a
              key={href}
              href={href}
              aria-current={currentPath === href ? "page" : undefined}
            >
              <Icon aria-hidden="true" />
              <span>{label}</span>
            </a>
          ))}
        </nav>
      );
    }

In a router-based app, use its Link component and current-location API. The anchor example is for plain navigation.

## Style and test

Use flex or grid, a consistent icon size and gap, and a visible focus ring. At small widths, do not hide labels without another accessible name. Check that the current page is clear beyond color alone.

## Exercises and answers

1. Why is the nav given an aria-label?
   Answer: It identifies this navigation landmark, especially if a page has several nav regions.

2. Why use href as the map key?
   Answer: It is a stable identifier for each unique route in this example.

## Challenge and answer

Challenge: Add a “Help” link and test keyboard use.

Answer: Import a help icon from the selected pack, add a stable link entry, render it with the visible “Help” text, then tab through the links and verify visible focus and the correct current-page state.

## Key takeaway

Use semantic links and visible labels; icons reinforce navigation but do not replace it.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React accessibility](https://react.dev/learn)

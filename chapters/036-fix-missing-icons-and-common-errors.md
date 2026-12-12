# Chapter 36: Fix Missing Icons and Common Errors

## Diagnose the import first

If an icon does not render or the build cannot find it, check:
1. Is react-icons installed in this workspace?
2. Is the package subpath spelled correctly?
3. Does the icon export exist in this installed version?
4. Is the component imported with the exact capitalization?
5. Is the SVG hidden by CSS, zero-sized, or the same color as its background?
6. Did the development server need a restart?

A module error and an invisible icon are different problems. Read the actual error message and inspect the rendered element in browser tools.

## Common examples

Wrong set path:

    import { FaBeer } from "react-icons/fi";

Correct the path to the pack that exports FaBeer, using the current catalog. For invisible SVG, inspect computed width, height, color, opacity, display, and parent overflow.

## Exercises and answers

1. The build says an export is missing. What should you verify?
   Answer: Package version, exact export name, and set subpath.

2. The import succeeds but nothing is visible. What next?
   Answer: Inspect SVG markup and computed CSS dimensions/colors/visibility.

## Challenge and answer

Challenge: A Tailwind class is present in JSX but absent from CSS.

Answer: Ensure the build scans that file and that the class appears as a complete static string; dynamic concatenation may not be detected. Check framework configuration and rebuild.

## Key takeaway

Separate import-resolution problems from rendering and CSS problems, then inspect evidence.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)

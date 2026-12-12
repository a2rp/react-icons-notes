# Chapter 8: Choose an Icon Pack and Understand Import Paths

## Packs organize icons

React Icons groups icons by their original icon set. The subpath in an import selects the pack; the exported component name identifies the icon. For example, the docs show Font Awesome imports from react-icons/fa. Other prefixes and paths depend on the pack and package version.

    import { FaUser } from "react-icons/fa";
    import { FiUser } from "react-icons/fi";

Both symbols represent a user, but they come from different visual families. Avoid mixing many styles on one screen unless there is a design reason.

## Choose beyond appearance

Compare stroke versus filled style, available weights, readability at small sizes, brand rules, and the original icon set’s license. React Icons is an aggregator; licenses may differ by upstream set. Check the icon picker and source project before publishing.

## Examples

A thin outline search icon may fit a quiet toolbar. A filled warning symbol may be easier to spot next to an error. Keep size and stroke/weight style consistent within the same interface.

## Exercises and answers

1. What does react-icons/fi select?
   Answer: The Feather icon set family exposed by React Icons.

2. Why check the original set’s license?
   Answer: Different upstream sets can have different license and attribution terms.

## Challenge and answer

Challenge: Pick icons for home, delete, and company-brand links in one product.

Answer: Choose a coherent general-purpose pack for home and delete; use an official brand asset only if the brand’s guidance permits it; verify each pack’s license and use consistent stroke/fill treatment.

## Key takeaway

Choose a pack for visual consistency and licensing, then verify its exact import path.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

# Chapter 10: Import an Icon by Name

## Match the export and the set

Import the icon as a named JavaScript export from the right subpath. Capitalization matters. The documentation or icon picker is the best source for the current export name.

    import { LuSearch } from "react-icons/lu";

    export function SearchIcon() {
      return <LuSearch />;
    }

If the editor cannot find the export, check three things: the package is installed; the subpath exists in your installed version; and the exact named export is spelled correctly.

## One import per needed symbol

You can import multiple icons from one set:

    import { LuSearch, LuUser, LuSettings } from "react-icons/lu";

Keep imports grouped and remove icons that are no longer used. Avoid dynamic string imports for simple static UI because static imports are easier for tooling to analyze and for teammates to search.

## Exercises and answers

1. Are named exports case-sensitive?
   Answer: Yes; use the exact name shown by the current catalog.

2. Can you import a Font Awesome icon from a Lucide subpath?
   Answer: No. Use the correct icon set path for that export.

## Challenge and answer

Challenge: You need search and settings icons from one family. Write the import and render both.

Answer:

    import { LuSearch, LuSettings } from "react-icons/lu";

    function Actions() {
      return <div><LuSearch /><LuSettings /></div>;
    }

Check that both exports exist in your installed version.

## Key takeaway

The icon component name and icon-set subpath must match the installed package’s exports.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

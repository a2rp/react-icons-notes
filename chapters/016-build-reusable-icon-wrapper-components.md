# Chapter 16: Build Reusable Icon Wrapper Components

## Centralize repeated rules

If every icon in a toolbar needs the same size and alignment, a wrapper can keep those rules consistent. A wrapper should stay simple and should not hide accessibility or styling decisions.

    function ToolbarIcon({ Icon, label }) {
      return (
        <span className="toolbar-icon" aria-hidden="true">
          <Icon />
        </span>
      );
    }

    <ToolbarIcon Icon={FiSearch} label="Search" />

This wrapper is decorative-only. If the icon conveys meaning without nearby text, do not hide it; give the parent control an accessible name. A more flexible wrapper might accept className, size, or decorative props, but make the API explicit.

## Avoid over-generalizing

Do not create a giant component with dozens of special cases for every icon. A wrapper is useful when repeated styling or behavior exists. Keep the original icon import close to the feature that uses it so the pack and export remain discoverable.

## Exercises and answers

1. What problem does a wrapper solve?
   Answer: It centralizes repeated styles or behavior.

2. Does aria-hidden on an icon wrapper label a button?
   Answer: No. The button still needs its own accessible name if it has no visible text.

## Challenge and answer

Challenge: Create a reusable icon-plus-label component for links.

Answer: Accept Icon, href, and children; render an anchor with the SVG marked decorative and visible text as children; apply consistent gap and alignment styles. Do not render a link without a meaningful accessible name.

## Key takeaway

Reuse repeated rules, but keep each icon’s meaning and parent behavior clear.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

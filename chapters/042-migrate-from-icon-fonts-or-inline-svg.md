# Chapter 42: Migrate from Icon Fonts or Inline SVG

## Migrate in small steps

A project may use icon fonts, CSS classes, copied SVG markup, or several libraries. Replace one feature at a time so you can compare appearance, accessibility, and bundle behavior. Search for font class names and inline SVG patterns, then map each use to a named React Icons component or an appropriate custom asset.

## Migration checklist

1. Inventory current icons and their visual meaning.
2. Identify the original icon set and license.
3. Find equivalent React Icons exports.
4. Preserve labels, titles, aria-hidden, and focus behavior.
5. Match size, stroke/fill, color, and alignment.
6. Remove obsolete font files or CSS only after confirming no remaining usage.
7. Run visual, accessibility, and production build tests.

Do not replace every SVG automatically; some contain unique artwork or animation that should remain custom.

## Exercises and answers

1. Why inventory before deleting the old font?
   Answer: Other pages may still depend on its glyphs or CSS.

2. What should a migration preserve besides the appearance?
   Answer: Semantics, licensing, interaction, accessible names, and responsive behavior.

## Challenge and answer

Challenge: A legacy CSS class for a delete icon appears in 15 components. Plan a safe migration.

Answer: Search all references; identify the current glyph and source; create a reusable React component or wrapper; migrate one screen; compare visuals and accessibility; migrate remaining screens; remove the font only when tests confirm no usages remain.

## Key takeaway

Migrate incrementally and preserve behavior, not just pixels.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [SVG specification overview](https://developer.mozilla.org/docs/Web/SVG); [React DOM common props](https://react.dev/reference/react-dom/components/common)

# Chapter 40: Create a Reusable Custom SVG React Component

## Turn trusted artwork into a component

A small custom SVG can be wrapped in a React component to reuse size, color, and accessibility rules. Keep the SVG markup from a trusted source, and expose only the props your design needs.

    function BrandMark({ size = 24, title }) {
      const decorative = !title;
      return (
        <svg
          width={size}
          height={size}
          viewBox="0 0 24 24"
          role={title ? "img" : undefined}
          aria-hidden={decorative ? "true" : undefined}
          aria-label={title}
        >
          <circle cx="12" cy="12" r="10" fill="currentColor" />
        </svg>
      );
    }

This is a teaching example, not a production brand logo. Validate SVG paths and accessibility behavior. If using a custom component inside a labeled button, the button’s label may be enough and the SVG can remain decorative.

## Avoid unsafe injection

Do not place arbitrary user-provided SVG strings into dangerouslySetInnerHTML. SVG can contain active or external content; use sanitized, trusted assets and a safe build pipeline.

## Exercises and answers

1. Why use a viewBox?
   Answer: It defines the coordinate system used to scale the SVG drawing.

2. Should user-provided SVG be injected directly into the page?
   Answer: No. Use trusted assets and safe handling.

## Challenge and answer

Challenge: Add className support without breaking accessibility.

Answer: Type and forward className to the SVG; keep title or aria-hidden behavior explicit; test both titled and decorative uses with accessibility tooling.

## Key takeaway

A reusable custom SVG component should expose a small API, preserve semantics, and use trusted markup.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [SVG specification overview](https://developer.mozilla.org/docs/Web/SVG); [React DOM common props](https://react.dev/reference/react-dom/components/common)

# Chapter 4: How React Icons Works

## From import to SVG

When you import an icon component, your source code refers to a named export from one icon-set subpath. Your bundler resolves that module, and React renders the component as SVG markup in the browser.

    import { IoHomeOutline } from "react-icons/io5";

    function HomeLink() {
      return <a href="/"><IoHomeOutline /> Home</a>;
    }

The import path identifies the icon pack; the exported name identifies a specific symbol. The component is not a font glyph. It becomes SVG in the rendered page, so it can inherit CSS color and size rules like other inline elements.

## Why named imports help

The project’s documentation describes using ES module imports so projects can include the icons they use. Still, bundle output depends on the bundler, package version, and application configuration. Import only what you need and inspect production output if bundle size matters.

Do not render an icon name as a string and expect React to find a component:

    // This is text, not a component:
    <span>IoHomeOutline</span>

Instead, import and render the component itself.

## Exercises and answers

1. What does the subpath io5 mean in the example?
   Answer: It selects an icon set from the library.

2. Does React Icons turn icon names into font glyphs?
   Answer: No. It renders SVG-based React components.

## Challenge and answer

Challenge: Explain the chain from source code to visible icon.

Answer: The import resolves an exported icon component; React renders it in JSX; the resulting SVG is styled by inherited or explicit styles and painted by the browser.

## Key takeaway

Choose the correct icon set, import a component, and render it as JSX.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

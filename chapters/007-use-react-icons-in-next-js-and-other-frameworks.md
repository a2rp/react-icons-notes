# Chapter 7: Use React Icons in Next.js and Other Frameworks

## The React component still needs a React app

React Icons is installed as a dependency and imported into a React component. In Next.js, that can be a server-rendered component when it only renders SVG. A component that adds browser state, click handlers, or browser APIs may need to be a client component under the framework’s current rules.

    import { FiHome } from "react-icons/fi";

    export default function Page() {
      return <h1><FiHome /> Home</h1>;
    }

Use the current framework and React Icons documentation for the exact file and rendering conventions. The example is intentionally simple and has no browser behavior.

## Framework checklist

- Install the package in the application workspace that builds the component.
- Import from the correct set subpath.
- Keep server components free of browser-only APIs.
- Add client boundaries only where interactions need them.
- Check that the deployed runtime supports the package version.

Other React frameworks follow the same basic import-and-render pattern, but their build settings and server/client rules may differ.

## Exercises and answers

1. Does a static SVG icon always require a client component?
   Answer: Not necessarily. Follow the framework’s current rules; simple rendering may work server-side.

2. What requires a client boundary in a server/client framework?
   Answer: Browser interactions or APIs that require client-side execution.

## Challenge and answer

Challenge: A page renders a static house icon, and a separate button toggles its color using state. How should you split the components?

Answer: Keep the static icon in a server-rendered component if supported. Put the stateful toggle in a client component, import the icon there, and pass only necessary props across the boundary.

## Key takeaway

React Icons renders React components, while each framework decides where those components may run.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)

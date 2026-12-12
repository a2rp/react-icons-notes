# Chapter 32: Server Rendering, Hydration, and Client Frameworks

## SVG components can be rendered with React

React Icons components produce SVG markup and can participate in React rendering. In server-rendered frameworks, a static icon can often be rendered with its surrounding server component. Browser state and event handling still follow the framework’s client-component rules.

Hydration expects the server output and client render to agree. Avoid changing icon choice based on browser-only state during the first render. If a theme depends on local storage, use the framework’s documented theme strategy to avoid a flash or mismatch.

## Example

    import { FiHome } from "react-icons/fi";

    export default function Page() {
      return <h1><FiHome aria-hidden="true" /> Home</h1>;
    }

The example is static. Add client behavior only when the component needs interaction or browser APIs.

## Exercises and answers

1. What can cause a hydration mismatch?
   Answer: Different markup or icon choice between server render and initial client render.

2. Does a static icon automatically need browser JavaScript?
   Answer: Not necessarily; framework behavior depends on the component and configuration.

## Challenge and answer

Challenge: A dark-mode icon switches during hydration and flashes. What do you investigate?

Answer: Check whether server and client begin with different theme values; use the framework’s supported theme initialization and CSS variables; keep initial markup deterministic; isolate browser-only state to the appropriate client boundary.

## Key takeaway

Render static icons deterministically and follow framework-specific server/client boundaries.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

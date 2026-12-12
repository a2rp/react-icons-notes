# Chapter 47: Glossary, Review Checklist, and Next Steps

## Glossary

- Accessibility: Designing so people with different abilities can use the interface.
- Component: A reusable React function or object that describes UI.
- Decorative icon: An icon that adds visual style but no extra meaning.
- Icon pack: An upstream icon collection exposed through a React Icons subpath.
- JSX: Syntax for describing React UI inside JavaScript or TypeScript.
- Named import: Importing a specific exported component by its exact name.
- SVG: Scalable Vector Graphics markup for vector drawings.
- Tree shaking: Build-time removal of unused exports when tooling can prove they are unused.
- Upstream license: The license of the original icon set from which an icon comes.

## Final review checklist

    [ ] Import each icon from the correct set-specific path
    [ ] Use visible text or accessible names for controls
    [ ] Hide only decorative icons from assistive technology
    [ ] Keep size, color, and alignment in design tokens
    [ ] Test focus, contrast, responsive layout, and reduced motion
    [ ] Use trusted SVG assets and avoid unsafe HTML injection
    [ ] Check each upstream icon-set license and brand policy
    [ ] Run tests and inspect production build after package updates

## Exercises and answers

1. What should you verify before shipping a brand icon?
   Answer: Official brand rules and the icon set’s applicable license.

2. What is the central accessibility rule for icon-only controls?
   Answer: Give the button or link a clear accessible name and visible focus.

## Challenge and answer

Challenge: Explain a safe React Icons workflow to a new teammate in four steps.

Answer: Find the symbol in the official catalog and check its set/license. Import the exact named component and render it in JSX. Style it through the application’s tokens and label its surrounding control accessibly. Test the real production build and update behavior from current official docs.

## Key takeaway

React Icons works best when icons are imported intentionally, styled consistently, labeled accessibly, and checked against the license of the source set.

## Next steps

Complete the navigation, toolbar, and dashboard projects. Revisit the official React Icons documentation when package exports or upstream icon sets change. Review icon licenses and accessibility in each real project.


## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

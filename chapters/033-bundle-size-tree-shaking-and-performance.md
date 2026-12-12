# Chapter 33: Bundle Size, Tree Shaking, and Performance

## Import only what you use

The standard usage is a named import from one set subpath:

    import { FiSearch, FiUser } from "react-icons/fi";

Static imports make dependencies visible to tooling and teammates. Remove unused imports and avoid loading an entire catalog at runtime. Actual output depends on package version, bundler, and build configuration, so inspect the production bundle rather than assuming.

## Measure before optimizing

Use the framework’s analyzer or bundle report to identify large modules. Compare before and after one change. A few inline SVGs may have little impact; a large number of icons across many sets could matter. Lazy-load an entire feature when it is genuinely large and rarely used, not every tiny icon.

## Exercises and answers

1. Does importing two icons guarantee a particular bundle size?
   Answer: No. The bundler and package output also affect results.

2. How do you know whether an optimization helped?
   Answer: Measure the production build before and after.

## Challenge and answer

Challenge: A page imports dozens of icons from several packs. Propose a review.

Answer: Identify which icons are actually used; standardize packs where design permits; use explicit named imports; analyze the built output; lazy-load large features only if measurements justify it; rerun visual and accessibility tests.

## Key takeaway

Use explicit imports and real bundle measurements instead of assumptions.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons package](https://www.npmjs.com/package/react-icons); [Vite build guide](https://vite.dev/guide/build.html)

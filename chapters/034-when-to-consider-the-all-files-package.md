# Chapter 34: When to Consider the All-Files Package

## Know the alternative and its trade-off

React Icons documentation has described an all-files package with per-icon file imports for certain build environments. The project README has also warned that this option had not received a new release for some time and can take longer to install. Package status can change, so check the current official README and release history before choosing it.

For most modern projects, start with the standard react-icons package and documented named imports. Consider an alternative only when your bundler or framework has a concrete compatibility problem and the package is maintained for your environment.

## Decision checklist

- Does the current standard package work with your production build?
- Is the alternative actively maintained and compatible with your React version?
- Does it improve measured output or solve a documented limitation?
- Does it increase install time, dependency count, or update burden?
- Can the team reproduce and audit the chosen setup?

## Exercises and answers

1. Should every large app automatically switch to all-files?
   Answer: No. Measure and verify maintenance status first.

2. Which source should confirm current package activity?
   Answer: The official repository, package registry, and release notes.

## Challenge and answer

Challenge: Standard imports build correctly and the bundle analyzer shows icons are a tiny part of the app. Should you migrate?

Answer: Probably not. There is no measured problem to solve, while migration adds effort and potential maintenance cost.

## Key takeaway

Choose an alternate packaging strategy only for a verified need and current supported package.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons package](https://www.npmjs.com/package/react-icons); [Vite build guide](https://vite.dev/guide/build.html)

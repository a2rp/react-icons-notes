# Chapter 35: Upgrade and Maintain the Package

## Upgrade deliberately

A dependency update can change package exports, build behavior, icon catalogs, or peer dependency expectations. Review the release notes and migration guidance, update the lockfile using the project’s package manager, and test the app before deployment.

A safe sequence:
1. Read the official changelog and current package metadata.
2. Update the version in a branch.
3. Run unit, accessibility, and production build tests.
4. Check icons that were renamed or removed.
5. Review bundle output and visual snapshots.
6. Merge and deploy with a rollback plan.

Avoid using an unbounded version range in a way that bypasses your team’s update review. Keep security updates moving through a regular process.

## Exercises and answers

1. Why should you read changelogs before upgrading?
   Answer: They describe breaking changes, fixes, and required migration steps.

2. What should you commit for reproducible dependency updates?
   Answer: The manifest and the matching lockfile.

## Challenge and answer

Challenge: A version update removes an icon export used by the app.

Answer: Check the release notes and catalog; find a supported replacement in the intended icon pack; update imports and visual tests; confirm license and accessibility; deploy only after the build passes.

## Key takeaway

Treat package updates as small, tested changes rather than blind installs.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
